## 📖 Guia de Uso: Ferramenta Log de Turno

Este manual orienta o passo a passo para preencher, gerenciar e gerar os relatórios de transição de turno para a plataforma Slack.

---

### 🕒 Passo 1: Identificação e Escala de Turno

O primeiro bloco serve para registrar quem está trabalhando e qual período está sendo encerrado.

1. **Selecione o Turno:** Clique em um dos três botões superiores para definir a transição correspondente:
   * `🌙 Madrugada → Manhã`
   * `☀️ Manhã → Tarde`
   * `🌆 Tarde → Noite`
2. **Data do Turno:** O sistema puxa automaticamente a data atual, mas você pode alterá-la clicando no calendário se necessário.
3. **Responsável:** Selecione o seu usuário na lista de tags do Slack (ex: `@seu.usuario`).
4. **Equipe chegando no turno:** O sistema listará a escala padrão do próximo horário. 
   * **Dica:** Clique em cima do nome de um colega para desmarcá-lo (ele ficará riscado `✕`) caso ele tenha faltado ou não esteja disponível para o turno.

---

### 📨 Passo 2: Resumo do Turno Anterior

Neste campo, insira de forma resumida as **pendências que você herdou** da equipe anterior ou o status de tarefas que continuaram sob sua supervisão ao longo do seu período.
* *Exemplo:* `Aguardando técnico credenciado para manutenção da fechadura da portaria principal.`

---

### 📊 Passo 3: Situação das Reservas e Documentos

Gerencie as pendências administrativas da recepção e portaria de forma numérica e direta:

* **Check-ins pendentes:** Altere o número para quantos hóspedes ainda são aguardados para dar entrada.
* **Reservas não aprovadas:** Insira a quantidade de reservas com problemas de validação ou antifraude.
* **Documentação pendente:** Se houver reservas sem documento, clique no botão **"＋ Adicionar reserva"** e digite o número da reserva correspondente. Você pode adicionar quantas precisar ou clicar no `✕` ao lado para remover.

---

### 🛗 Passo 4: Infraestrutura — Elevadores

Monitore e reporte o funcionamento dos elevadores do condomínio:
* Por padrão, todos começam sinalizados como `✓ operacional`.
* Se algum elevador apresentar falhas ou quebrar, **desative o interruptor (toggle switch)** dele.
* O painel mudará para a cor vermelha (`⚠ com defeito`) e abrirá uma caixa de texto. Digite detalhes sobre o problema (ex: *Equipamento parado para manutenção preventiva, empresa técnica acionada*).

---

### 🗂️ Passo 5: Registro de Ocorrências

Esta é a seção dinâmica da ferramenta. Você pode abrir novas ocorrências no sistema de duas formas:

#### Opção A: Abertura Inteligente (Via Número de Reserva)
No campo **"Abertura por nº de reserva"**, digite o número identificador e clique em **"Abrir card"** (ou pressione a tecla *Enter*). Isso cria um card fixado com o número daquela reserva em destaque.

#### Opção B: Nova Ocorrência Manual
Caso seja um evento geral do condomínio (que não envolva uma reserva específica), clique no botão **"＋ Nova ocorrência manual"** no final della seção.

#### Preenchendo os Detalhes da Ocorrência:
Ao abrir qualquer card de ocorrência, configure as seguintes opções:

1. **Tipo de Ocorrência:** Selecione a categoria ideal (Realocação 🔄, Empréstimo 📦, Reclamação ⚠️, Manutenção 🛠️, Entrega 📬, Reforma 🏗️, ou Log Customizado ✏️).
2. **Apartamento (Autocomplete):** No campo de texto, comece a digitar o número do apartamento ou o código interno da unidade. O sistema trará uma lista instantânea baseada nos dados cadastrados. Clique na opção correta para fixá-la.
3. **Horário:** Defina a hora exata em que o evento aconteceu.
4. **Campos Dinâmicos:** Dependendo do tipo escolhido, novos campos específicos vão aparecer (ex: escolher entre itens de empréstimo padrão como *Secador* ou *Ferro*, ou digitar a empresa responsável por uma reforma).
5. **✨ Botão Gerar Descrição:** Após preencher o apartamento, horário e detalhes extras, clique no botão azul **"✨ Gerar descrição"**. O sistema criará um texto padrão automatizado! Se achar necessário, você pode editar ou complementar o texto gerado na caixa logo abaixo.

---

### 📝 Passo 6: Observações Gerais e Finalização

1. **Informações Adicionais:** Use o último campo de texto da página para qualquer aviso rápido que não se encaixe como ocorrência formal de hóspede (ex: *Vistoria realizada nos corredores, organização do setor de achados e perdidos...*).
2. **Salvamento Automático (Autosave):** Não se preocupe em perder dados. No topo direito da tela, o indicador de salvamento mostra que tudo está seguro na memória local do navegador. Se fechar a janela sem querer, os dados continuam lá quando reabrir.
3. **Limpar Tudo:** Se quiser começar um relatório do zero absoluto no próximo turno, clique no botão vermelho **"🗑 Limpar tudo"** no topo da tela e confirme a ação.

---

### 🚀 Passo 7: Exportando para o Slack

Com tudo devidamente preenchido e revisado, role até o final da página:

1. Clique no botão azul **"🚀 Gerar log para o Slack"**.
2. Uma caixa escura surgirá logo abaixo, exibindo o relatório perfeitamente diagramado com emojis, divisórias de linhas e as marcações corretas dos usuários.
3. Clique no botão verde **"📋 Copiar log"**.
4. Abra o canal correspondente no aplicativo do **Slack**, clique na caixa de mensagem e simplesmente cole (**Ctrl + V** ou clicar com o botão direito e colar).