# LangChain Chains Examples

This repository contains practical examples of different types of LangChain chains, demonstrating various AI workflow patterns using OpenAI and Anthropic models.

## Overview

This project showcases four different chain patterns commonly used in LangChain applications:

1. **Simple Chain** - Basic linear processing
2. **Sequential Chain** - Multi-step processing pipeline
3. **Parallel Chain** - Concurrent processing with multiple models
4. **Conditional Chain** - Branching logic based on input analysis

## Prerequisites

Before running these examples, ensure you have:

- Python 3.8 or higher
- OpenAI API key
- Anthropic API key (for parallel and conditional chains)
- Required Python packages (see Installation)

## Installation

1. Clone this repository:
```bash
git clone <repository-url>
cd langchain-chains-main
```

2. Install required dependencies:
```bash
pip install langchain-openai langchain-anthropic python-dotenv pydantic
```

3. Create a `.env` file in the project root with your API keys:
```env
OPENAI_API_KEY=your_openai_api_key_here
ANTHROPIC_API_KEY=your_anthropic_api_key_here
```

## Examples

### 1. Simple Chain (`simple_chain.py`)

A basic linear chain that demonstrates the fundamental LangChain pattern: **Prompt → Model → Parser**.

**Features:**
- Single prompt template
- OpenAI model integration
- String output parsing
- ASCII graph visualization

**Use Case:** Generate interesting facts about any topic

**Example Output:**
```
5 interesting facts about cricket:
1. Cricket is the second most popular sport in the world after soccer
2. A cricket match can last up to 5 days (Test matches)
3. The longest cricket match lasted 14 days
4. Cricket is played in over 100 countries
5. The first international cricket match was played in 1844
```

### 2. Sequential Chain (`sequential_chain.py`)

A multi-step processing pipeline where the output of one step becomes the input of the next.

**Features:**
- Two sequential prompt templates
- Chained processing: Generate report → Summarize report
- Linear workflow with data passing between steps

**Use Case:** Generate detailed reports and then create summaries

**Workflow:**
1. Generate detailed report on a topic
2. Create a 5-point summary from the generated report

### 3. Parallel Chain (`parallel_chain.py`)

Demonstrates concurrent processing using multiple models to handle different tasks simultaneously.

**Features:**
- Parallel execution with `RunnableParallel`
- Multiple AI models (OpenAI + Anthropic)
- Concurrent processing of different tasks
- Result merging

**Use Case:** Process educational content to create both study notes and quiz questions

**Workflow:**
1. Process text with two different models in parallel:
   - Generate study notes (OpenAI)
   - Create quiz questions (Anthropic)
2. Merge both outputs into a single document

### 4. Conditional Chain (`conditional_chain.py`)

Implements branching logic based on input analysis using `RunnableBranch`.

**Features:**
- Sentiment analysis using Pydantic models
- Conditional branching based on analysis results
- Different response strategies for different inputs
- Structured output parsing

**Use Case:** Automated customer feedback response system

**Workflow:**
1. Analyze feedback sentiment (positive/negative)
2. Branch to appropriate response template based on sentiment
3. Generate contextually appropriate responses

## Running the Examples

Each example can be run independently:

```bash
# Simple chain
python simple_chain.py

# Sequential chain
python sequential_chain.py

# Parallel chain
python parallel_chain.py

# Conditional chain
python conditional_chain.py
```

## Key Concepts Demonstrated

### Chain Composition
- **Linear Chains**: `prompt | model | parser`
- **Sequential Chains**: `prompt1 | model | parser | prompt2 | model | parser`
- **Parallel Chains**: `RunnableParallel({...})`
- **Conditional Chains**: `RunnableBranch(...)`

### Output Parsing
- **String Output**: `StrOutputParser()` for simple text
- **Pydantic Output**: `PydanticOutputParser()` for structured data

### Model Integration
- **OpenAI**: `ChatOpenAI()` for GPT models
- **Anthropic**: `ChatAnthropic()` for Claude models

### Visualization
All examples include `chain.get_graph().print_ascii()` to visualize the chain structure.

## Customization

### Adding New Prompts
Create new `PromptTemplate` instances with your custom templates:

```python
prompt = PromptTemplate(
    template='Your custom template with {variable}',
    input_variables=['variable']
)
```

### Using Different Models
Replace the model initialization:

```python
# For different OpenAI models
model = ChatOpenAI(model="gpt-4", temperature=0.7)

# For different Anthropic models
model = ChatAnthropic(model_name="claude-3-opus-20240229")
```

### Adding Custom Parsers
Create custom output parsers for structured data:

```python
from pydantic import BaseModel, Field

class CustomOutput(BaseModel):
    result: str = Field(description="The processed result")
    confidence: float = Field(description="Confidence score")

parser = PydanticOutputParser(pydantic_object=CustomOutput)
```

## Error Handling

The examples include basic error handling through LangChain's built-in mechanisms. For production use, consider adding:

- Try-catch blocks around chain invocations
- Input validation
- API rate limiting
- Retry logic for failed requests

## Contributing

1. Fork the repository
2. Create a feature branch
3. Add your chain examples
4. Update this README
5. Submit a pull request

## License

This project is open source and available under the [MIT License](LICENSE).

## Resources

- [LangChain Documentation](https://python.langchain.com/)
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [Anthropic API Documentation](https://docs.anthropic.com/)
- [Pydantic Documentation](https://pydantic-docs.helpmanual.io/)
