
# Treinando uma IA de Aprendizagem: Explore o Poder do NotebookLM

> Projeto desenvolvido no curso **Universia - Primeiros Passos em Power BI**, da [DIO (Digital Innovation One)](https://www.dio.me/).

## 📌 Contexto e Objetivos

Para este desafio, escolhi como assunto de interesse a trajetória e a metodologia de investimentos de **Guilherme Benchimol**, empreendedor e ex-CEO/fundador da XP Investimentos.

**Objetivo de estudo:** criar um "segundo cérebro" digital baseado nos ensinamentos de Guilherme Benchimol, reunindo em um único lugar sua trajetória empreendedora, sua visão de mercado financeiro e, principalmente, sua metodologia de investimentos — de forma que esse material sirva como base de consulta e revisão no futuro.

## 📚 Curadoria de Fontes

Foram selecionadas e carregadas no NotebookLM as seguintes fontes:

### Livro
- **Na Raça: Como Guilherme Benchimol criou a XP e iniciou a maior revolução do mercado financeiro brasileiro** (PDF)

### Vídeos
- [Vídeo 1](https://youtu.be/Vy6U1jgNm1k?si=d5qQlT8r7nHoOCky)
- [Vídeo 2](https://youtu.be/WYSusHl3lV0?si=ZzCL2O1N7TT730mZ)
- [Vídeo 3](https://youtu.be/IV2ShfDFc44?si=cFNSjNCsYmkEsB2a)

### Artigos
- [Forbes — Notícias sobre Guilherme Benchimol](https://forbes.com.br/noticias-sobre/guilherme-benchimol/)
- [Terra — Fundador da XP, Guilherme Benchimol, 50: "A gente foi vendo na prática que a vida real é muito diferente daquela que a gente coloca no Excel"](https://www.terra.com.br/economia/fundador-da-xp-guilherme-benchimol-50-a-gente-foi-vendo-na-pratica-que-a-vida-real-e-muito-diferente-daquela-que-a-gente-coloca-no-excel,e3e0b63c7437f6cc5c3b71c059d0538b8tzva3s7.html)

## 🧠 Engenharia de Prompts e "Cicatrizes"

Abaixo estão os prompts estratégicos testados no NotebookLM, com base nas fontes carregadas (livro + vídeos + artigos), e um resumo das respostas obtidas.

### Prompt 1 — "Como posso começar no mundo de investimentos baseado na metodologia?"

A IA estruturou a resposta em 6 pilares extraídos das fontes:

1. **Educação financeira primeiro** — entender os conceitos básicos (ações, renda fixa, funcionamento do mercado) antes de investir; nada de atalhos.
2. **Sair da "cultura dos grandes bancos"** — buscar plataformas abertas ("shoppings de investimentos") para comparar produtos, evitando o conflito de interesse dos bancos tradicionais.
3. **Usar um assessor de investimentos** — descrito como o "médico das finanças", que acompanha os objetivos de vida do cliente no longo prazo.
4. **Diversificar e pensar no longo prazo** — assumir riscos calculados e manter disciplina diante das oscilações de curto prazo.
5. **Aplicar a lógica da "fronteira eficiente"** — começar pelo que traz mais resultado com menor risco/esforço, testando antes de escalar.
6. **Mentalidade correta** — humildade intelectual, disciplina (analogia com o esporte) e ética, sem buscar atalhos ilícitos.

### Prompt 2 — "Pode me explicar sobre renda fixa e renda variável, lados positivos e negativos de cada uma dessas rendas?"

A IA comparou as duas modalidades:

- **Renda Fixa** (CDBs, Tesouro Direto, LCIs/LCAs, poupança): positivo é a segurança/previsibilidade e juros historicamente altos no Brasil; negativo são as taxas abusivas de bancos tradicionais e o retorno limitado quando a Selic cai.
- **Renda Variável** (ações, FIIs, opções): positivo é o potencial de valorização exponencial em ciclos de alta e a geração de riqueza no longo prazo; negativo é a alta volatilidade (ex: quedas de mais de 50% em crises como 2008) e a exigência de mais preparo técnico/emocional.
- **Síntese da metodologia:** usar a renda fixa como proteção e a renda variável como motor de crescimento do patrimônio, evitando o vício brasileiro de concentrar tudo em títulos públicos/bancários.

### Prompt 3 — "Como alguém pode montar uma carteira do zero com menos risco de perdas?"

A IA trouxe 6 passos com foco em mitigação de risco:

1. Aplicar a **fronteira eficiente** ("frutas baixas") — começar pela renda fixa de qualidade.
2. **Começar pequeno e testar hipóteses** — postura conservadora ("devagar é rápido"), só alocar capital pesado em teses já validadas.
3. **Diversificação como regra de ouro** — nunca depender de um único tipo de ativo.
4. Contar com o **assessor de investimentos** como guia de gestão de risco.
5. Manter a **educação financeira contínua** — entender o que se está comprando para não entrar em pânico nas crises.
6. **Foco no longo prazo** — paciência e preservação de capital em vez de tentar "brincar" com o dinheiro no curto prazo.

### Dificuldades / Observações (troubleshooting)

Não foram encontradas dificuldades significativas durante o processo. As perguntas foram formuladas de forma direta e contextualizada (mencionando a metodologia de Guilherme Benchimol), o que fez o NotebookLM cruzar bem as informações entre o livro e os artigos/vídeos já na primeira tentativa, sem necessidade de reformulação dos prompts.

## 📖 Miniguia de Estudo (Entrega Final)

### Resumo estruturado

**1. A base é a educação financeira**
A XP nasceu de cursos, e para Benchimol o investidor só ganha confiança quando entende o que está comprando. Sem atalhos: primeiro se aprende como o mercado funciona, depois se investe.

**2. Independência em relação aos grandes bancos**
Um dos pilares da tese de Benchimol é o combate ao conflito de interesses dos bancos tradicionais, que empurram produtos próprios em vez de olhar para o interesse do cliente. A alternativa é usar plataformas abertas ("shoppings de investimentos"), onde dá pra comparar produtos de diferentes instituições.

**3. O papel do assessor de investimentos**
Chamado por Benchimol de "médico das finanças", o assessor deve conhecer os objetivos de vida do cliente e ajudar a administrar riscos ao longo dos anos — diferente do gerente de banco generalista.

**4. Diversificação e longo prazo**
O investidor brasileiro tende a concentrar tudo em renda fixa (títulos públicos/bancários). A metodologia da XP defende diversificar a carteira e alongar os prazos, usando:
- **Renda fixa** como proteção (segurança e previsibilidade, mas com risco de taxas abusivas em bancos e retorno menor quando a Selic cai);
- **Renda variável** como motor de crescimento (potencial de valorização exponencial no longo prazo, mas com alta volatilidade e exigência de preparo técnico/emocional).

**5. A lógica da "fronteira eficiente" (frutas baixas)**
Tanto nos negócios quanto nos investimentos, Benchimol busca primeiro o que traz mais retorno com menor risco/esforço. Na prática: começar pequeno, validar a estratégia e só então acelerar o investimento.

**6. Postura conservadora para começar do zero**
Benchimol se descreve como um investidor "medroso": só aloca capital pesado em teses já comprovadas. Isso se traduz em "devagar é rápido" — testar hipóteses com pouco capital antes de aumentar a exposição.

**7. Mentalidade por trás do método**
Humildade intelectual (reconhecer erros e corrigir a rota rápido), disciplina vinda do esporte, e ética — sucesso sem atalhos ilícitos — são tão parte da metodologia quanto os conceitos técnicos.

### Glossário

| Termo | Definição |
|-------|-----------|
| **CDB** | Certificado de Depósito Bancário — título de renda fixa em que o investidor empresta dinheiro a um banco em troca de juros. |
| **CDI** | Certificado de Depósito Interbancário — taxa de referência usada para comparar a rentabilidade de investimentos de renda fixa no Brasil. |
| **Selic** | Taxa básica de juros da economia brasileira; referência para o rendimento da renda fixa como um todo. |
| **Renda Fixa** | Modalidade de investimento em que as regras de remuneração são conhecidas no momento da aplicação (ex: CDB, Tesouro Direto, LCI/LCA). |
| **Renda Variável** | Modalidade de investimento cujo retorno não é garantido e varia conforme o mercado (ex: ações, FIIs, opções). |
| **FII (Fundo Imobiliário)** | Fundo de renda variável que investe em ativos do mercado imobiliário. |
| **Fronteira Eficiente** | Conceito (de Markowitz) usado por Benchimol para buscar o maior retorno possível com o menor risco/esforço — as "frutas baixas". |
| **Assessor de Investimentos** | Profissional independente que orienta o investidor na escolha de produtos e na gestão de risco, sem vínculo exclusivo com um banco — o "médico das finanças". |
| **Shopping de Investimentos** | Plataforma aberta onde o investidor compara produtos financeiros de diferentes instituições em um só lugar (modelo que a XP popularizou no Brasil). |
| **Bull Market** | Período de mercado em alta, com valorização consistente dos ativos de renda variável. |

### Prompts reutilizáveis para revisão

- "Baseado na metodologia de Guilherme Benchimol, como eu aplicaria [conceito X] na minha situação financeira atual?"
- "Compare [renda fixa / renda variável / diversificação] com outros conceitos citados no livro, apontando prós e contras segundo as fontes."
- "Quais foram os principais erros ou aprendizados de Guilherme Benchimol na trajetória da XP que podem ser aplicados fora do mercado financeiro?"
- "Resuma em tópicos os pilares da mentalidade de investidor defendida por Benchimol, com uma frase de exemplo para cada um."
- "Crie um quiz de 5 perguntas sobre os conceitos de renda fixa, renda variável e fronteira eficiente com base nas fontes carregadas."

---

*Projeto entregue como parte do desafio "Treinando uma IA de Aprendizagem: Explore o Poder do NotebookLM" — curso Universia - Primeiros Passos em Power BI, DIO.*
