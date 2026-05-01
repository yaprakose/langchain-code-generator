# AI Code & Test Generator with LangChain

This project is a simple AI-powered code generation tool built with LangChain.

It uses Sequential Chains to:

* Generate short code snippets based on a task
* Automatically generate tests for the produced code

## Features

* Built with LangChain
* Uses PromptTemplate
* Uses SequentialChain pipeline
* CLI argument support with argparse
* Environment variable support with python-dotenv

## Technologies

* Python
* LangChain
* OpenAI API
* argparse
* dotenv

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/langchain-code-generator.git
cd langchain-code-generator
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file:

```env
OPENAI_API_KEY=your_api_key
```

## Usage

Example:

```bash
python main.py --task "sort a list of numbers" --language "python"
```

## Example Output

Generated code:

```python
def sort_numbers(numbers):
    return sorted(numbers)
```

Generated test:

```python
def test_sort_numbers():
    assert sort_numbers([3,1,2]) == [1,2,3]
```

## Project Structure

```plaintext
.
├── main.py
├── Pipfile
├── Pipfile.lock
├── .gitignore
└── README.md
```

## Future Improvements

* Add support for multiple LLM providers
* Add better testing frameworks
* Add web interface with FastAPI or Streamlit
* Improve prompt engineering

## Author

Yaprak Köse
Computer Engineering Student
