# Getting Started
Depending on your needs, you can get started by using the CLI tool, or embed frags in your own project.

## CLI tool
The CLI tool is a simple way to experience what Frags can do for you.

### Installation
* Head to the [GitHub Releases](https://github.com/theirish81/frags/releases?q=cli&expanded=true) for the CLI and
  download the latest binary for your platform.
* Make the binary executable (*Nix systems: `chmod +x <file_name>`)
* Binaries are not signed and will trigger a security alert on most systems, so you will need to bypass the security
  check.
* Run the binary once to generate the configuration file `.env`
* Configure the `.env` file with your desired settings

### Basic configuration
The main choice to make is the `AI_ENGINE` setting. Currently supported values are: `gemini` and `ollama`.

Secondly, you will need to choose the `MODEL`. For `gemini` a possible value is `gemini-2.5-pro`, for `ollama` its our
beloved `qwen3:latest`

**Note:** if you use **Google Gemini** you will need a **Google Cloud** account and a **Vertex enabled service account
key.**


Sample configuration:
```
GEMINI_SERVICE_ACCOUNT_PATH=gemini.json
GEMINI_PROJECT_ID=myproject-473810
GEMINI_LOCATION=global
PARALLEL_WORKERS=1
MODEL=gemini-2.5-pro
AI_ENGINE=gemini

TEMPERATURE=0.6
TOP_K=40
TOP_P=0.9
USE_K_FORMAT=false
```

### Check
Let's use the simplest command:
```sh
frags ask "What is the meaning of life?"
```
If you receive an answer, then you're lucky!

## Library
If you need to embed Frags in your own project, follow the next steps.
**Notice:** I recommend that you gain some familiarity with the CLI first to grasp the basic concepts.

### Installation
* Download the latest Frags:
    ```
    go get github.com/theirish81/frags
    ```
* Choose an AI implementation between `gemini` and `ollama`:
  ```
  go get github.com/theirish81/frags/gemini
  ```
  or
  ```
  go get github.com/theirish81/frags/ollama
  ```
* Integrate the most basic [[session|Sessions]] and run it:
  ```go
  // instantiate the Google SDK client according to your own settings
  client := newGeminiClient() 
  
  // instantiate the frags AI implementation
  ai := gemini.NewAI(client, gemini.Config{
            Temperature: 0.5,
            TopK:        40,
            TopP:        0.9,
            Model:       "gemini-2.5-pro",
        }, log)
      mgr := frags.NewSessionManager()
  
  // define the most basic session
  mgr.Sessions = frags.Sessions{
      "default": {
          Prompt: "what is the meaning of life?",
      },
  }
  
  // run it and produce a Map as result
  runner := frags.NewRunner[frags.ProgMap](mgr, frags.NewFileResourceLoader("."), ai)
  res, err := runner.Run(nil)
  fmt.Println(err, (*res)["default"])
  ```