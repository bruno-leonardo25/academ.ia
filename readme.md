# 🏋️ Academ.ia

**Academ.ia** é uma aplicação web que monta um **plano de treino personalizado** a partir de um questionário rápido, usando a API do **Google Gemini**. Feita com HTML, CSS e JavaScript puros, sem framework e sem backend.

<p align="center">
  <img src="docs/images/formulario.png" width="720" alt="Questionário do Academ.ia com objetivo, meta, lesões, dias de treino e preferências">
</p>

## 📌 Como funciona

1. **Você responde 11 perguntas** sobre o seu perfil:
   - objetivo (emagrecer, ganhar massa muscular, melhorar resistência, saúde geral ou reabilitação) e meta com prazo;
   - lesões ou limitações físicas e condições de saúde (com campo para descrever quando a resposta é "sim");
   - dias por semana e melhor horário para treinar;
   - atividade favorita e preferência por treinos curtos e intensos ou longos e moderados;
   - o que mais te desmotiva, alimentação e sono.
2. **O app valida as respostas** e monta um prompt pedindo ao Gemini que aja como um profissional de educação física, nutrição e treinamento esportivo, levando em conta lesões e condições de saúde.
3. **O Gemini responde em HTML**, e o plano aparece logo abaixo do formulário com três partes:
   - resumo do perfil;
   - plano de treino semanal;
   - dicas de alimentação, recuperação e motivação.

<p align="center">
  <img src="docs/images/resultado.png" width="720" alt="Plano de treino gerado: resumo do perfil, tabela semanal e dicas">
</p>

> A resposta acima é um exemplo de saída, para ilustrar o formato.

Também há uma página com **3 sugestões de música** para treinar (carrossel com vídeos do YouTube e link para uma playlist) e uma página com os **integrantes** do projeto.

<p align="center">
  <img src="docs/images/playlist.png" width="720" alt="Carrossel com sugestões de música para o treino">
</p>

## 🎯 Tecnologias

- HTML5 e CSS3
- JavaScript (Vanilla)
- Google Gemini API (`gemini-2.0-flash`, requisição REST via `fetch`)
- YouTube Embed (playlist musical)

## ⚙️ Como usar

1. Clone o repositório:

   ```bash
   git clone https://github.com/bruno-leonardo25/academ.ia.git
   cd academ.ia
   ```

2. Gere uma chave da API do Gemini no [Google AI Studio](https://aistudio.google.com/app/apikey) e coloque-a em `scripts/scripts.js`:

   ```js
   const API_KEY = "SUA_CHAVE_AQUI";
   ```

3. Abra o `index.html` no navegador (ou sirva a pasta com `python -m http.server`).

4. Preencha o formulário e clique em **Gerar Planilha de Treino**.

> ⚠️ **Nunca faça commit da sua chave.** Como o app roda só no navegador, a chave fica visível para quem abrir a página: use-a apenas localmente. Para publicar o site, a chamada ao Gemini precisaria passar por um backend que guarde a chave.

## 🗂️ Estrutura do projeto

```text
academ.ia/
├── index.html              # Questionário e área do plano gerado
├── views/
│   ├── integrantes.html    # Integrantes do projeto
│   └── playlist.html       # Sugestões de música
├── scripts/
│   ├── scripts.js          # Validação do formulário, prompt e chamada ao Gemini
│   └── script_playlist.js  # Carrossel de músicas
├── style/
│   └── style.css           # Estilos globais
├── img/                    # Logo e fotos dos integrantes
└── docs/images/            # Capturas usadas neste README
```

## 🔒 Requisitos

- Navegador moderno (Chrome, Firefox, Edge)
- Conexão com a internet
- Chave da API do Gemini

## 👨‍💻 Autores

- **Cesar Leonardo** — [CMLeonardo](https://github.com/CMLeonardo)
- **Bruno Leonardo** — [bruno-leonardo25](https://github.com/bruno-leonardo25)
- **Matheus Ferreira** — [MatBr173](https://github.com/MatBr173)

## 📄 Licença

Projeto de uso educacional e experimental. Consulte os termos da Google AI para uso da API Gemini.

---

🎧 *"A motivação te traz aqui. O hábito te mantém."*
