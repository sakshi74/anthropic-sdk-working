# Anthropic SDK Practice Notebook

A comprehensive Jupyter notebook demonstrating various features and capabilities of the Anthropic API and Claude AI models.

## Overview

This notebook provides hands-on examples of working with the Anthropic SDK, covering everything from basic API calls to advanced agentic workflows with extended thinking and tool use. It's designed for developers looking to learn and experiment with Claude's capabilities.

## Contents

### 1. Basic API and Tool Calls
- Setting up the Anthropic client
- Making simple API requests
- Basic tool calling (weather example)
- Understanding the tool use workflow

### 2. Extended Thinking
- Introduction to extended thinking mode
- Configuring thinking budgets
- Practical examples using Claude Sonnet 4.5
- Understanding thinking output vs. final responses

### 3. Agentic Workflows
- Building multi-step agentic systems
- Tool use with web search and calculator
- Processing tool results in conversation loops
- Handling multi-turn interactions

### 4. Complex Use Cases
- **Market Research System**: Multi-agent research workflow
- **Marketing Campaign Generator**: End-to-end campaign creation with extended thinking
- Practical demonstrations of Claude's analytical capabilities

## Prerequisites

- Python 3.7+
- Anthropic API key ([Get one here](https://console.anthropic.com/))
- Google Colab account (optional, but recommended)

## Installation

```bash
pip install anthropic openai
```

## Setup

1. Clone or download this notebook
2. Open in Jupyter or Google Colab
3. Add your Anthropic API key:
```python
ANTHROPIC_API_KEY = "your-api-key-here"
```

## Key Features Demonstrated

### Tool Calling
The notebook shows how to define and use custom tools with Claude, including:
- Weather lookup
- Web search integration
- Calculator functions
- Multi-step tool orchestration

### Extended Thinking
Learn how to enable Claude's extended thinking mode for:
- Complex problem solving
- Multi-step reasoning
- Strategic planning
- In-depth analysis

### Agentic Workflows
Build autonomous agents that can:
- Make multiple API calls
- Use tools iteratively
- Handle errors and edge cases
- Process and synthesize information

## Models Used

- **claude-sonnet-4-5-20250929**: Primary model for most examples
- Demonstrates latest Claude capabilities including extended thinking

## Example Use Cases

1. **Weather Query**: Simple tool use demonstration
2. **Market Research**: Multi-agent research system with specialized analysts
3. **Marketing Campaign**: Complete campaign generation with extended thinking

## Best Practices Highlighted

- Proper error handling
- Token budget management
- Tool definition patterns
- Conversation state management
- Extracting and parsing tool results

## Notes

- The notebook uses Google Colab by default but can run in any Jupyter environment
- Some cells contain placeholder API keys - remember to add your own
- Extended thinking requires appropriate token budgets (examples use 10,000-30,000 tokens)
- Tool use requires careful schema definition and result processing

## Resources

- [Anthropic API Documentation](https://docs.anthropic.com/)
- [Claude Models Overview](https://docs.anthropic.com/claude/docs/models-overview)
- [Tool Use Guide](https://docs.anthropic.com/claude/docs/tool-use)
- [Extended Thinking Documentation](https://docs.anthropic.com/claude/docs/extended-thinking)

## License

This is a practice/educational notebook. Please refer to Anthropic's API terms of service for usage guidelines.

## Contributing

Feel free to extend this notebook with additional examples or use cases. Some ideas:
- Document processing workflows
- Code generation and analysis
- Multi-modal interactions (images + text)
- Batch processing examples
- Streaming responses

## Troubleshooting

**Common Issues:**
- **API Key Errors**: Ensure your API key is correctly set and has sufficient credits
- **Token Limits**: Adjust max_tokens if hitting limits
- **Tool Use Errors**: Verify tool schemas match the expected format
- **Extended Thinking**: Requires sufficient thinking_budget allocation

## Contact

For questions about the Anthropic API, visit [Anthropic Support](https://support.anthropic.com/)