# MCP Manager Project

[![GitHub stars](https://img.shields.io/github/stars/wronai/mcp?style=social)](https://github.com/wronai/mcp/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/wronai/mcp?style=social)](https://github.com/wronai/mcp/network/members)
[![GitHub issues](https://img.shields.io/github/issues/wronai/mcp)](https://github.com/wronai/mcp/issues)
[![GitHub pull requests](https://img.shields.io/github/issues-pr/wronai/mcp)](https://github.com/wronai/mcp/pulls)
[![Tests](https://img.shields.io/github/actions/workflow/status/wronai/mcp/test.yml?label=tests)](https://github.com/wronai/mcp/actions)
[![License](https://img.shields.io/badge/license-Apache%202.0-green)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-docker%20%7C%20kubernetes-lightgrey)](https://github.com/wronai/mcp)
[![Dependencies](https://img.shields.io/badge/dependencies-docker%20%7C%20prometheus%20%7C%20grafana-blue)](https://github.com/wronai/mcp)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

## 🚀 Quick Start

```bash
# Instalacja
./scripts/setup-mcp.sh

# Uruchomienie
docker-compose up -d

# Dostęp do aplikacji
http://localhost:3000
```

## 📁 Struktura projektu

- `/services` - Definicje usług MCP
- `/monitoring` - Konfiguracja Prometheus i Grafana
- `/tests` - Testy E2E (Playwright)
- `/scripts` - Skrypty pomocnicze
- `/config` - Pliki konfiguracyjne
- `/docs` - Dokumentacja

## 📚 Dokumentacja

Szczegółowa dokumentacja znajduje się w katalogu `/docs`.

## 🧪 Testy

```bash
npm run test:e2e
```

## 📊 Monitoring

- Grafana: http://localhost:3001
- Prometheus: http://localhost:9090

## 🤝 Contributing

Zobacz [CONTRIBUTING.md](docs/CONTRIBUTING.md) dla szczegółów.

## 📄 Licencja

Apache Software License - zobacz [LICENSE](LICENSE) dla szczegółów.
