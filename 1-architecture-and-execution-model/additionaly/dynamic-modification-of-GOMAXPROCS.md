# Допустимые сценарии с динамическим изменением GOMAXPROCS

Например, можно встретить следующие сценарии, где `GOMAXPROCS` изменяется в процессе работы приложения:

1. **Реконфигурация через системный сигнал.**
В этом случае предполагается, что системный администратор по необходимости может отправить определённый сигнал, и это приведёт к тому, что приложение по новой читает конфиги и в том числе может быть изменено значение `GOMAXPROCS`.
Пример:

```go
package main

import (
	"encoding/json"
	"fmt"
	"log"
	"os"
	"os/signal"
	"runtime"
	"syscall"
)

type Config struct {
	MaxProcs int `json:"max_procs"`
}

func main() {
	// Канал для получения системных сигналов.
	signals := make(chan os.Signal, 1)

	// SIGHUP — перечитать конфигурацию.
	// SIGINT и SIGTERM — завершить приложение.
	signal.Notify(
		signals,
		syscall.SIGHUP,
		syscall.SIGINT,
		syscall.SIGTERM,
	)
	defer signal.Stop(signals)

	log.Printf("Приложение запущено. PID: %d", os.Getpid())

	// Основной цикл обработки сигналов.
	for sig := range signals {
		switch sig {
		case syscall.SIGHUP:
			if err := reloadConfig(); err != nil {
				log.Printf("Ошибка обновления конфигурации: %v", err)
			}

		case syscall.SIGINT, syscall.SIGTERM:
			log.Println("Завершение приложения")
			return
		}
	}
}

func reloadConfig() error {
	config, err := readConfigFile("/etc/myapp/config.json")
	if err != nil {
		return err
	}

	if config.MaxProcs < 1 {
		return fmt.Errorf(
			"некорректное значение max_procs: %d",
			config.MaxProcs,
		)
	}

	// Изменяем GOMAXPROCS и получаем предыдущее значение.
	old := runtime.GOMAXPROCS(config.MaxProcs)

	log.Printf(
		"GOMAXPROCS изменён: %d → %d",
		old,
		config.MaxProcs,
	)

	return nil
}

func readConfigFile(filename string) (Config, error) {
	var config Config

	data, err := os.ReadFile(filename)
	if err != nil {
		return config, err
	}

	if err := json.Unmarshal(data, &config); err != nil {
		return config, err
	}

	return config, nil
}
```

Использование со стороны системного администратора:

```bash
go build -o myapp main.go
./myapp
```

В другом терминале изменяем конфигурацию:

```bash
# Создаём конфигурацию.
sudo mkdir -p /etc/myapp

echo '{"max_procs": 2}' | sudo tee /etc/myapp/config.json

# Отправляем сигнал работающему приложению.
kill -HUP $(pidof myapp)
```

2. **Динамическая настройка для отдельных фаз выполнения.**
Например, есть приложение, которое на старте выполняет большой объём подготовительных работ. Так вот, в фазе подготовки мы можем не ограничивать доступные процессоры, а в фазе последующей работы — ограничить степень параллелизма Go-кода до двух.
Например:

```go
// Сервер с отдельными фазами выполнения
func main() {
    // Фаза 1: интенсивная подготовка
    prepareRenderingAssets()

    // Фаза 2: режим распределения задач
    runtime.GOMAXPROCS(2)
    startRenderWorkers()
    coordinateRenderRequests()
}
```

Но в любом случае не стоит пытаться ограничивать ресурсы из приложения, если нет чёткого обоснования.
В большинстве случаев достаточно использовать значение по умолчанию или конфигурировать приложение на старте.

> Важно!
>
> Установка GOMAXPROCS выше доступного вычислительного параллелизма обычно не даёт преимуществ.