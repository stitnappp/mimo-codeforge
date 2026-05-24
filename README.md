# MIMO CodeForge

[![Python](https://img.shields.io/badge/python-3.10+-blue.svg)](https://python.org)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/tests-passing-brightgreen.svg)](#testing)

I developed MIMO CodeForge, an AI-powered code generation and refactoring platform using Xiaomi MiMo API. The system automates legacy code modernization by analyzing existing codebases, identifying technical debt, and generating refactored code with unit tests. The core pipeline uses MiMo v2.5-pro f...

## Features
- Multi-agent orchestration with MiMo API
- Smart model routing (v2.5-pro, v2.5-vl, TTS)
- Token optimization (90%+ efficiency)
- DAG-based workflow engine
- Real-time monitoring

## Quick Start
```bash
pip install mimo-codeforge-30nb
mimo-codeforge-30nb run workflow.yaml
```

## License
MIT
