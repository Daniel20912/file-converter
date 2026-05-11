# 📄 File Conversion API

API REST desenvolvida com **Java + Spring Boot** para conversão de arquivos entre diferentes formatos de documentos e imagens.

> ⚡ Foco em **conversões confiáveis**, **tratamento consistente de erros** e **arquitetura limpa**.

---

## 🚀 Visão Geral

Esta API permite que clientes (frontend, Postman, etc.) enviem arquivos via `multipart/form-data` e recebam o arquivo convertido como resposta.

O projeto foi projetado com foco em:

- 📦 Simplicidade de uso
- 🛡️ Robustez no tratamento de erros
- ⚙️ Execução em ambiente containerizado
- 📊 Comportamento previsível

---

## 🧰 Stack Tecnológica

| Tecnologia | Descrição |
|---|---|
| **Java 17** | Linguagem principal |
| **Spring Boot** | Framework web |
| **JODConverter (LibreOffice)** | Conversão de documentos |
| **Apache PDFBox** | Manipulação de PDFs |
| **ImageIO** | Processamento de imagens |
| **Docker** | Containerização |
| **Oracle Cloud (OCI)** | Infraestrutura de deploy |

---

## 📚 Documentação da API

Acesse o **Swagger UI**:

🔗 [https://api-converter.duckdns.org/swagger-ui/index.html](https://api-converter.duckdns.org/swagger-ui/index.html)

---

## 📊 Conversões Suportadas

### 📄 Documentos

| Formato de Entrada | Formatos de Saída |
|---|---|
| **Word** (DOC / DOCX) | PDF, PDF/A *(arquivamento básico)*, TXT |
| **TXT** | DOCX |
| **PDF** | TXT *(apenas se houver texto extraível)* |
| **PowerPoint** (PPT / PPTX) | PDF, TXT *(extração de texto dos slides)* |
| **Excel** (XLS / XLSX) | PDF, TXT *(extração textual)* |

> ⚠️ Excel → PDF pode ajustar escala, paginação e layout.

---

### 🖼️ Imagens

**Formatos de entrada suportados:** JPG / JPEG, PNG, WEBP

| Formato de Entrada | Formatos de Saída |
|---|---|
| JPG / JPEG / PNG / WEBP | PNG, JPEG, WEBP |

---

## 🔗 Endpoints da API

### 🖼️ Imagens

| Endpoint | Conversão |
|---|---|
| `POST /api/v1/conversions/images/to-png` | Imagem → PNG |
| `POST /api/v1/conversions/images/to-jpeg` | Imagem → JPEG |
| `POST /api/v1/conversions/images/to-webp` | Imagem → WEBP |

### 📄 Documentos

| Endpoint | Conversão |
|---|---|
| `POST /api/v1/conversions/documents/to-pdf` | Documento → PDF |
| `POST /api/v1/conversions/documents/to-pdfa` | Documento → PDF/A |
| `POST /api/v1/conversions/documents/to-docx` | TXT → DOCX |
| `POST /api/v1/conversions/documents/to-txt` | Documento → TXT |

---

## ❌ Conversões Não Suportadas

Decisões intencionais para manter a confiabilidade da API:

- PDF → Word (DOC / DOCX)
- PDF → Excel / PowerPoint
- PDF → PDF/A
- Imagem → PDF / Word / TXT
- TXT → PDF
- Excel → Word
- PowerPoint → Word

---

## ⚙️ Como Usar

### 📥 Requisição

- **Método:** `POST`
- **Content-Type:** `multipart/form-data`
- **Campo:** `file`

### 📌 Exemplo com cURL

```bash
curl -X POST https://api-converter.duckdns.org/api/v1/conversions/documents/to-pdf \
  -F "file=@arquivo.docx" \
  -o arquivo.pdf
```

### 📤 Resposta

**✅ Sucesso:** retorna o arquivo convertido como binary stream.

**❌ Erro:** retorna um JSON com a descrição do problema.

### 📌 Status HTTP

| Status | Descrição |
|---|---|
| `200` | Conversão realizada com sucesso |
| `400` | Arquivo inválido ou ausente |
| `415` | Tipo ou conversão não suportada |
| `422` | Arquivo não processável |
| `500` | Erro interno inesperado |

---

## ⚠️ Limitações Conhecidas

- 📦 Tamanho máximo: **10MB**
- 🔒 Arquivos protegidos por senha não são suportados
- 📄 PDFs sem texto (baseados em imagem) não permitem extração de conteúdo
- 🖋️ Fontes proprietárias podem ser substituídas no PDF gerado
- 📊 Excel → PDF pode sofrer ajustes de layout; planilhas largas são reduzidas para caber na página
- 📽️ PowerPoint → TXT extrai apenas conteúdo textual dos slides
- 🖼️ Não há suporte a OCR (imagens → texto)

---

## 🧠 Decisões de Design

O projeto segue os seguintes princípios:

- ✔️ Validação realizada no **controller**
- ✔️ Lógica de negócio encapsulada no **service**
- ✔️ Tratamento global de exceções via `GlobalExceptionHandler`
- ✔️ Separação clara entre domínio de **documentos** e **imagens**
- ✔️ Conversões não confiáveis são explicitamente evitadas

---

## 🐳 Deploy

A aplicação é executada via **Docker** com:

- LibreOffice instalado no container
- Ambiente Linux isolado
- Deploy em instância Linux na **Oracle Cloud Infrastructure (OCI)**

---

## 📊 Características Técnicas

- Processamento **síncrono**
- Conversões baseadas em **arquivos temporários**
- **Limpeza automática** de arquivos temporários
- Tratamento de erros **centralizado**
- API **stateless**

---

## 📄 Licença

Projeto desenvolvido para fins de **estudo e portfólio**.

---

## 👨‍💻 Autor

**Daniel Oliveira**

---

## ⭐ Considerações Finais

Este projeto foi construído com foco em:

- Qualidade de código
- Decisões técnicas conscientes
- Simplicidade com robustez

Não busca suportar todas as conversões possíveis, mas sim as que **fazem sentido e funcionam bem**.
