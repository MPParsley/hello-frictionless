# Hello Frictionless

A hello world [Frictionless Data Package](https://specs.frictionlessdata.io/) demonstrating the specification with a simple multilingual greetings dataset.

## Structure

```
├── datapackage.json       # Data Package descriptor
├── data/
│   └── hello.csv          # Greetings in multiple languages
└── .github/
    └── workflows/
        └── validate.yml   # GitHub Action to validate the package
```

## Data

The package contains a single CSV resource (`data/hello.csv`) with "Hello World" greetings in five languages:

| id | greeting          | language |
|----|-------------------|----------|
| 1  | Hello World       | English  |
| 2  | Hola Mundo        | Spanish  |
| 3  | Bonjour le Monde  | French   |
| 4  | Hallo Welt        | German   |
| 5  | Ciao Mondo        | Italian  |

## Validation

The GitHub Actions workflow automatically validates the data package on every push and pull request using the [frictionless-py](https://github.com/frictionlessdata/frictionless-py) framework. It runs three steps:

1. **Validate** — checks `datapackage.json` and its resources against the spec
2. **Describe** — prints the inferred metadata
3. **Extract** — reads and displays the CSV data

### Run locally

```bash
pip install frictionless
frictionless validate datapackage.json
```
