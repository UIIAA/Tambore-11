# Diagnóstico Tamboré 11

Quiz gamificado single-file (HTML + CSS + JS) para coletar diagnóstico estratégico do condomínio.

## Rodar localmente

```bash
cd "/Users/marcoscruz/Downloads/Eu mesmo/Pessoal /Fernando Folder/App + Forms"
python3 -m http.server 8000
```

Abra: http://localhost:8000

## Integração com Google Sheets (5 minutos)

O envio usa **Google Apps Script Web App** — é o caminho mais rápido, sem backend e sem chaves de API.

### 1. Criar a planilha
- Vá em https://sheets.new
- Renomeie para `Tamboré 11 - Diagnóstico`
- Na primeira linha, crie os cabeçalhos:

```
Timestamp | Nome | Unidade | Email | Eixo | Pergunta | Resposta
```

### 2. Colar o script
No menu: **Extensões → Apps Script**. Apague o código padrão e cole:

```javascript
function doPost(e) {
  try {
    const data = JSON.parse(e.postData.contents);
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheets()[0];
    const ts = data.timestamp || new Date().toISOString();
    const id = data.identity || {};
    data.answers.forEach(a => {
      sheet.appendRow([ts, id.nome || "", id.unidade || "", id.email || "", a.eixo, a.pergunta, a.resposta]);
    });
    return ContentService.createTextOutput(JSON.stringify({ok: true})).setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService.createTextOutput(JSON.stringify({ok: false, error: String(err)})).setMimeType(ContentService.MimeType.JSON);
  }
}
```

### 3. Publicar como Web App
- Clique em **Implantar → Nova implantação**
- Tipo: **App da Web**
- Executar como: **Eu**
- Quem tem acesso: **Qualquer pessoa**
- Clique **Implantar** → autorize → copie a **URL do app da Web**

### 4. Colar a URL no app
Abra `index.html` e edite a linha no topo do `<script>`:

```javascript
const SHEETS_URL = "https://script.google.com/macros/s/AKfycby.../exec";
```

Salve, recarregue o navegador. Pronto — respostas caem na planilha.

## Notas

- Respostas são salvas automaticamente no `localStorage` (nada se perde ao recarregar).
- Sem URL configurada, o botão "Enviar" copia o diagnóstico para a área de transferência como fallback.
- Estrutura: single-file, sem build, sem dependências. Para publicar, basta subir o `index.html` em qualquer hospedagem estática (Vercel, Netlify, GitHub Pages).
