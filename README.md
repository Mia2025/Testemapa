# Mapa Vivo — leitor do Estudo Numerológico Pessoal

Site de um arquivo só: `index.html`.

## O que faz

1. O cliente do Roger acessa o site e anexa o PDF do mapa que recebeu.
2. O sistema lê o PDF:
   - **PDF com texto selecionável** — lê na hora, sem custo nenhum.
   - **PDF em imagem** — a IA olha as páginas e lê o que está escrito, como uma
     pessoa leria. Leva alguns minutos.
3. Mostra uma tela de conferência com o que foi lido, para o cliente corrigir o que
   estiver diferente do documento dele.
4. Monta o calendário a partir da data do acesso, até onde o mapa alcança
   (no máximo 12 meses).
5. Exporta para o calendário do telefone em `.ics` — iPhone e Android.

## O que o sistema NÃO faz

Não gera mapa. Não inventa texto. Não reescreve o Roger.

A única conta que ele faz é o Dia Pessoal, com a fórmula escrita no próprio mapa, na
página "Dia pessoal": **Mês Pessoal + Dia Vigente, reduzido a um número, exceto 11 e 22.**
Os dois exemplos que o Roger dá nessa página foram usados como teste e batem.

Todo o resto — dias favoráveis, meses pessoais, anos pessoais, textos de cada dia,
cores, anjo, arcanos e assinatura — é lido do PDF.

A instrução dada à IA diz, literalmente, para nunca completar um número que ela não
conseguiu ler com clareza. Quando não lê, o campo vem em branco na tela de conferência
e o app avisa o que falta.

## O calendário

- Cada dia mostra o número do Dia Pessoal, colorido pela área daquele dia
  (finanças, amor e família, recolhimento, e assim por diante).
- Os dias favoráveis do mapa ficam destacados. São as datas que o Roger indica para
  marcar compromissos importantes: entrevistas, contratos, reuniões, decisões financeiras.
- Tocar em qualquer dia abre o texto do mapa para aquele dia, com o que é bom fazer e,
  quando o Roger escreve, o que ele pede evitar.

## Lembretes semanais que vão junto no `.ics`

- As cores favoráveis da pessoa.
- A assinatura indicada no mapa.
- A prece ao anjo, com o horário que o mapa informa.

## Publicar — leia isto antes

O app chama a API da Anthropic para ler mapas em imagem. Dentro do Claude, a chave é
fornecida automaticamente e funciona sem configuração. **Em hospedagem própria (Vercel,
Netlify, servidor), a chamada é recusada até você ligar a sua chave.**

Nunca coloque a chave dentro do `index.html`: qualquer pessoa que abrir o site consegue
ler o código-fonte e usar a sua chave.

O caminho correto no Vercel:

1. Crie uma conta na Anthropic e gere uma chave de API.
2. No projeto do Vercel, em **Settings → Environment Variables**, guarde a chave com o
   nome `ANTHROPIC_API_KEY`.
3. Crie o arquivo `api/ler.js` no repositório:

```js
export default async function handler(req, res) {
  if (req.method !== "POST") return res.status(405).end();
  const r = await fetch("https://api.anthropic.com/v1/messages", {
    method: "POST",
    headers: {
      "content-type": "application/json",
      "x-api-key": process.env.ANTHROPIC_API_KEY,
      "anthropic-version": "2023-06-01"
    },
    body: JSON.stringify(req.body)
  });
  res.status(r.status).json(await r.json());
}
```

4. No `index.html`, troque a linha da chamada:

```js
const r = await fetch("https://api.anthropic.com/v1/messages", {
```

por:

```js
const r = await fetch("/api/ler", {
```

5. Suba tudo no GitHub, importe no Vercel e clique em **Deploy**. Domínio próprio em
   **Settings → Domains**.

Mapas com texto selecionável não passam pela API e continuam funcionando mesmo sem
nada disso configurado.

## Como o cliente usa no telefone

1. Abre o link no navegador.
2. Toca em "Anexe o seu mapa em PDF" e escolhe o arquivo.
3. Confere os dados lidos e toca em "Gerar meu calendário".
4. Toca em "Enviar para o calendário do telefone". O `.ics` baixa; ao abrir, o celular
   pergunta em qual calendário adicionar.

## Limites que você precisa saber

- Ler um mapa em imagem custa chamadas de API. É cobrado por uso, por mapa lido.
  Mapas com texto selecionável não custam nada.
- **A saída mais barata e mais confiável é o Roger exportar o PDF com texto
  selecionável.** É uma configuração no programa dele. A leitura passa a ser
  instantânea e gratuita.
- O PDF é aberto dentro do aparelho do cliente. Quando o mapa é imagem, as páginas são
  enviadas para a API para serem lidas. Vale dizer isso na sua política de privacidade.
