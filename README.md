# One AI - LLM Gateway

A powerful and flexible gateway for interacting with multiple Large Language Models (LLMs) through a unified interface.

## Overview

One AI is an LLM gateway that simplifies integration with various language models. It provides a centralized entry point for managing requests, routing, and responses from different LLM providers, allowing developers to abstract away provider-specific complexity and switch between models seamlessly.

## Features

- **Unified API Interface** - Single interface to interact with multiple LLM providers
- **Provider Routing** - Intelligent routing of requests to different LLM backends
- **Request Management** - Handle, queue, and process LLM requests efficiently
- **Response Handling** - Standardized response formatting across different providers
- **Easy Integration** - Simple API for developers to integrate LLMs into their applications

## Getting Started

### Prerequisites

- Node.js 16+ (or your project's requirements)
- npm or yarn package manager

### Installation

```bash
git clone https://github.com/mark-ai26/one-ai.git
cd one-ai
npm install
```

### Usage

```javascript
// Example usage
const OneAI = require('one-ai');

const gateway = new OneAI();
const response = await gateway.query({
  model: 'gpt-4',
  prompt: 'Hello, how are you?'
});

console.log(response);
```

## Documentation

For more detailed documentation and API reference, please visit the [documentation](./docs) directory.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For issues, questions, or suggestions, please open an issue on GitHub.
