<div align="center">

<img src="https://img.shields.io/badge/Automa%C3%A7%C3%A3o%20%C2%B7%20Dados-F97316?style=for-the-badge" alt="Automação · Dados">

# Web Scraper

**Extração de citações e armazenamento em SQLite.**

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://python.org/)
[![Requests](https://img.shields.io/badge/Requests-2.32.3-green)](https://requests.readthedocs.io/)
[![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4.12.3-yellow)](https://www.crummy.com/software/BeautifulSoup/)

[Portfólio de ScxttZarek](https://github.com/ScxttZarek) · [Código-fonte](https://github.com/ScxttZarek/web-scraper)

</div>

---

## 🚀 Funcionalidades

- Raspagem de múltiplas páginas
- Extração de texto, autor e tags
- Armazenamento em banco SQLite
- Controle de páginas via argumento

## 📦 Como rodar

```bash
pip install -r requirements.txt
python web_scraper.py --pages 3 --db quotes.db
```

## 🧪 Exemplo de saída

```
Raspando página 1...
Raspando página 2...
Raspando página 3...
Salvas 30 citações em quotes.db
```

## 💾 Dados coletados

O argumento `--db` indica o arquivo SQLite de destino. Caso ele não exista, o script cria a tabela de citações automaticamente. As novas citações são acrescentadas às anteriores; executar o scraper novamente sobre as mesmas páginas pode gerar duplicatas.

Para uma coleta independente, use outro nome de banco de dados, como `quotes_teste.db`. Não envie bancos que contenham dados privados ao GitHub. O exemplo de código trata erros de requisição e ignora citações incompletas, mas não foi projetado para sites que exigem login.

## 📄 Licença

MIT

---

<div align="center">Projeto de <a href="https://github.com/ScxttZarek">ScxttZarek</a></div>
