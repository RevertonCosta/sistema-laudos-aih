# 🏥 Sistema de Preenchimento de Laudos AIH (SUS)

Aplicação web que agiliza o preenchimento dos laudos de **Autorização de Internação Hospitalar (AIH)** do SUS: o **Laudo de Troca** (mudança de procedimento) e o **Novo Laudo** (solicitação de internação). Os dados do paciente podem ser digitados ou extraídos automaticamente de uma imagem ou PDF por **OCR**, e o sistema gera o **PDF oficial já preenchido**, pronto para imprimir.

> Projeto desenvolvido a partir de uma necessidade real do setor de faturamento hospitalar, onde os laudos eram preenchidos à mão, campo a campo.
> Projeto Integrador · Graduação · Área: **Desenvolvimento de Sistemas**.

![Tela do Laudo de Troca](docs/prints/troca.png)

## ✨ Funcionalidades

- **Laudo de Troca (Anexo II)**: mudança de procedimento, procedimentos especiais e diárias de UTI/acompanhante.
- **Novo Laudo (Anexo I)**: solicitação de internação com justificativa clínica, CID-10, procedimento e dados do solicitante.
- **Geração do PDF oficial preenchido** com `pdf-lib`: os formulários do Ministério da Saúde ficam embutidos no código, e cada campo é escrito na posição exata (inclusive campos "quadriculados", dígito por dígito, como CNS, CEP e datas).
- **Importação por OCR** de captura de tela, foto ou scan, com 4 motores à escolha:
  - 🖥 **Tesseract.js**: roda no próprio navegador, offline e sem chave;
  - 🌐 **OCR.space**: API gratuita;
  - ✨ **Gemini Vision** e ☁ **Claude Vision**: modelos de IA que devolvem os campos já estruturados em JSON.
- **Leitura direta de PDF** (ficha do sistema hospitalar) com `pdf.js`, sem OCR, usando um parser dedicado.
- **Ajuste da imagem antes do OCR**: zoom, brilho, contraste e preto e branco.
- **Tela de revisão**: cada campo extraído vem com um nível de confiança e é destacado (ok, atenção ou crítico) para o usuário conferir antes de aplicar no formulário.
- **Busca automática do CID-10**: ao digitar o código, a descrição do diagnóstico é preenchida.
- **Tabela de procedimentos SUS**: importação de planilha Excel/CSV (`SheetJS`), busca por código ou descrição e preenchimento automático da descrição do procedimento. A tabela fica salva no navegador (`localStorage`).
- **Validações** de tamanho e formato dos campos (CNS com 15 dígitos, CNES com 7, CEP com 8 etc.).

## 🛠 Tecnologias

| Tecnologia | Uso |
|---|---|
| HTML5, CSS3 e JavaScript (ES2020+) | Interface e toda a lógica, sem framework e sem back-end |
| [pdf-lib](https://pdf-lib.js.org/) | Preenchimento e geração do PDF oficial |
| [PDF.js](https://mozilla.github.io/pdf.js/) | Extração de texto de PDFs importados |
| [Tesseract.js](https://tesseract.projectnaptha.com/) | OCR local no navegador |
| [SheetJS (xlsx)](https://sheetjs.com/) | Leitura da tabela de procedimentos em Excel/CSV |
| [FileSaver.js](https://github.com/eligrey/FileSaver.js) | Download do PDF gerado |
| APIs OCR.space, Google Gemini e Anthropic Claude (opcionais) | OCR e extração estruturada por IA |

## 🚀 Como executar

Não é preciso instalar nada: o sistema é um único arquivo HTML.

1. Clone o repositório:
   ```bash
   git clone https://github.com/RevertonCosta/sistema-laudos-aih.git
   ```
2. Abra o arquivo `index.html` no navegador (Chrome, Edge ou Firefox).
3. É preciso estar conectado à internet, porque as bibliotecas são carregadas por CDN.

Opcional: para usar o OCR por IA, informe sua própria chave de API (Gemini ou Claude) no campo indicado na aba **Importar Arquivo**. As chaves não são salvas nem enviadas a nenhum outro lugar além da API escolhida.

## 📸 Telas

| Novo Laudo | Importar Arquivo (OCR) | Procedimentos SUS |
|---|---|---|
| ![Novo Laudo](docs/prints/novo.png) | ![Importar](docs/prints/importar.png) | ![Procedimentos](docs/prints/proc.png) |

## 🧩 Como funciona

```
Imagem / PDF / digitação
        │
        ▼
  OCR (Tesseract, OCR.space, Gemini ou Claude)  ou  parser de PDF (pdf.js)
        │
        ▼
  Parser → campos com nível de confiança → tela de revisão
        │
        ▼
  Formulário (validação, CID-10, tabela de procedimentos)
        │
        ▼
  pdf-lib escreve cada campo no modelo oficial → PDF pronto para imprimir
```

## 🔒 Privacidade e LGPD

- Todo o processamento acontece **no navegador do usuário**; não há servidor nem banco de dados.
- Com o motor Tesseract, nenhuma imagem sai do computador.
- Este repositório **não contém dados reais de pacientes**. Os exemplos no código são fictícios.

## 👤 Autor

**Reverton Costa** · [GitHub](https://github.com/RevertonCosta)

## 📄 Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
