Fiber  is an  Express  inspired  web framework  built on top of  Fasthttp , the  fastest  HTTP engine for  Go . Designed to  ease  things up for  fast  development with   zero memory allocation   and  performance  in mind. 

---

    Tool Sponsors  - supporting Fiber with free IDE licenses and AI credits 

  &nbsp;

  &nbsp;

---

## ⚙️ Installation

Fiber requires **Go version `1.26` or higher** to run. If you need to install or upgrade Go, visit the [official Go download page](https://go.dev/dl/). To start setting up your project, create a new directory for your project and navigate into it. Then, initialize your project with Go modules by executing the following command in your terminal:

```bash
go mod init github.com/your/repo
```

To learn more about Go modules and how they work, you can check out the [Using Go Modules](https://go.dev/blog/using-go-modules) blog post.

After setting up your project, you can install Fiber with the `go get` command:

```bash
go get -u github.com/gofiber/fiber/v3
```

This command fetches the Fiber package and adds it to your project's dependencies.

## 🚚 Migrate

Coming from Fiber `v2`? The [Fiber CLI](https://github.com/gofiber/cli) can migrate your project to `v3` for you. Install it, then run the `migrate` command in your project's directory:

```bash
go install github.com/gofiber/cli/fiber@latest
fiber migrate --to v3
```

Review the changes and run your tests afterwards. Run `fiber migrate --help` to see all options, and see the [migration guide](https://docs.gofiber.io/whats_new#-migration-guide) for what changed in `v3`.

## ⚡️ Quickstart

The following web server responds with "Hello, World 👋!" on the root path. It shows the core concepts of Fiber: initializing an app, defining a route, and starting the server.

```go title="Example"
package main

import (
    "log"

    "github.com/gofiber/fiber/v3"
)

func main() {
    // Initialize a new Fiber app
    app := fiber.New()

    // Define a route for the GET method on the root path '/'
    app.Get("/", func(c fiber.Ctx) error {
        // Send a string response to the client
        return c.SendString("Hello, World 👋!")
    })

    // Start the server on port 3000
    log.Fatal(app.Listen(":3000"))
}
```

Run this Go program and visit `http://localhost:3000` in your browser to see the message.

## Zero Allocation

Fiber is optimized for **high-performance**, meaning values returned from **fiber.Ctx** are **not** immutable by default and **will** be reused across requests. As a rule of thumb, you **must** only use context values within the handler and **must not** keep any references. Once you return from the handler, any values obtained from the context will be reused in future requests. Visit our [documentation](https://docs.gofiber.io/#zero-allocation) to learn more.

## 🤖 Benchmarks

These tests are performed by [TechEmpower](https://www.techempower.com/benchmarks/#section=data-r19&hw=ph&test=plaintext). If you want to see all the results, please v
