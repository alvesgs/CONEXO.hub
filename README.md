# 🚀 Co.Nexo — Plataforma Integrada de Mentoria e Gestão (MVP)

> **Projeto:** Co.Nexo / Conex.hub  
> **Instituição:** SENAC Empreendedorismo  
> **Objetivo:** Resolver o caos operacional de planilhas manuais, proteger o histórico do programa em nuvem e garantir que o empreendedor nunca caia no "limbo" entre encontros ou pós-conclusão.

---

## 🌐 Como Executar o MVP

O servidor de desenvolvimento já está pronto e em execução:

```bash
# Caso precise rodar novamente:
npm install
npm run dev
```

Abra no seu navegador: **[http://localhost:5173/](http://localhost:5173/)**

---

## 👥 As 4 Visões & Dores Resolvidas

No topo da aplicação, você encontra o **seletor de visões (Role Switcher)** com alternância instantânea:

### 1. 👔 Recepção & Operação — Max
* **Fim do Quebra-Cabeça da Grade:** O sistema calcula slots compatíveis com os turnos presenciais de 4 horas (13h às 17h para Aline e 08h às 12h para Regis).
* **Alerta de Horário Órfão (Anti-Buraco):** Avisa visualmente quando há um número ímpar de entrevistas de 1 hora, impedindo que a consultora fique 1 hora ociosa.
* **Automação de Lembretes 24h:** Lista quem tem atendimento amanhã e gera o link direto do WhatsApp com mensagem acolhedora pré-formatada com 1 clique (`wa.me`).
* **Regra Rígida de Assiduidade:**
  * Cancelamentos com menos de 24h contam automaticamente como falta.
  * O sistema trava agendamentos e notifica desligamento ao atingir **2 faltas ou 3 reagendamentos**.
* **Cadastro de Balcão:** Fim das fichas de papel ou cópia manual do RD Station.

### 2. 👩‍💼 Consultora & Mentora — Aline
* **Prontuário Digital Unificado ("Diário de Bordo"):** Substitui pastas no OneDrive ("A.S.") e folhas soltas. Linha do tempo com diagnósticos, tarefas passadas e evolução do MEI em menos de 15 segundos.
* **Registro Ágil de Sessão:** Formulário rápido que alimenta o portal do aluno sem burocracia.
* **Minha Grade Semanal:** Visualização dos horários do turno e confirmação prévia para não ficar esperando na sala vazia.
* **Caixa de Dúvidas dos Alunos:** Responda dúvidas que os alunos mandam entre os encontros, acabando com os 15 dias de silêncio.
* **Biblioteca de Materiais:** Compartilhamento de calculadoras e modelos com os mentorados.

### 3. 👨‍🍳 Mentorado (Empreendedor) — Arthur Santana
* **Acolhimento & Próximo Encontro:** Informações claras da próxima sessão com a Aline (data, horário, sala 204 SENAC) e botão para confirmar presença com 1 clique.
* **Extrato de Assiduidade Transparente:** Arthur visualiza seu saldo de faltas (0 de 2) e reagendamentos (0 de 3) com orientações claras para evitar o desligamento.
* **Caderno de Exercícios & Checklist:** Visualização das tarefas que a Aline passou no encontro (ex: separar comprovantes da feira num envelope, parar com o fiado em papelão).
* **Canal Direto com a Mentora:** Arthur pode mandar dúvidas quando travar nas contas, sem esperar 15 dias no silêncio.
* **Trilha do MEI:** Rota clara para deixar a informalidade e não ser abandonado no pós-ciclo.

### 4. 📊 Coordenação Geral — Regis
* **Os 4 Grandes Números da Diretoria em 1 Clique:**
  1. Total de MEIs formalizados (e em processo).
  2. Total de horas de mentoria presencial executadas vs. horas ociosas evitadas.
  3. Taxa de No-Show (%) e índice de assiduidade do programa.
  4. Funil de avanço dos alunos por etapa.
* **Prevenção do Trauma de Dados Perdidos:**
  * **Persistência Protegida:** Armazenamento referencial que nunca se perde com uma célula apagada.
  * **Backup Cloud em JSON:** Download completo da base com 1 clique.
  * **Restauração Rápida:** Carregamento de backups prévios a qualquer momento.
  * **Exportação CSV/Excel:** Relatório pronto para anexar na prestação de contas da diretoria do SENAC.
* **Fila "Anti-Limbo" (30 e 60 dias):** Acompanhamento proativo de quem terminou o 5º encontro para checar a sobrevivência do negócio e abertura do MEI.
* **Radar Preventivo:** Detecção precoce de alunos com 1 falta antes de serem desligados.

---

## 🛠️ Tecnologias Utilizadas
* **React 19 + TypeScript**
* **Vite** para build ultrarrápido
* **TailwindCSS v4** para design responsivo e acessível
* **Lucide React** para iconografia
* **Local Cloud Engine:** Camada de persistência reativa com simulação de nuvem e rotina de backup/restauração.

roteiro

Lâmina 1: Capa (CONEXO.hub — Gestão completa para mentorados, mentores e gestão)

"Boa tarde a todos! Me chamo Gustavo Alves, e nós fazemos parte da turma de Desenvolvimento de Sistemas do Senac. Sejam muito bem-vindos à apresentação do CONEXO.hub, a plataforma que oferece uma gestão completa para mentorados, mentores, recepção e toda a gestão."

Lâmina 2: O que é o Co.Nexo?

*"Antes de prosseguir, quero saber: quem aqui já ouviu falar no programa Co.Nexo? Levanta a mão! (aguarda 2 segundos)

Agora pensem comigo: em Santo Antônio de Jesus, 94,7% das empresas ativas são pequenos negócios — e com certeza todo mundo aqui conhece algum empreendedor da nossa região. Quantos deles têm boas ideias de negócio na cabeça, mas deixam tudo engavetado por falta de orientação? Ou já têm um negócio de portas abertas, mas sentem que estão patinando no mesmo lugar sem sair do zero?

O Co.Nexo nasce para virar essa chave. Criado pelo Senac Bahia para cocriar soluções nas áreas de comércio, serviços e turismo: na prática, o programa oferece mentorias e capacitações para tirar ideias do papel, impulsionar os negócios já existentes e fortalecer o ecossistema empreendedor local."*

Parte 2: Dor do Empreendedor, Dinâmica e Operação (Artur ou Gustavo — definir quem assume)
Lâmina 3: Vantagens de participar

*"Turma, nós sabemos que empreender tem seus trancos e barrancos. Na rotina real, quem toca um negócio sofre com a solidão de ter que decidir tudo sozinho, com a insegurança de não saber se a conta vai fechar no fim do mês e com a falta de direção para se destacar da concorrência.

Para não deixar o empreendedor carregar esse peso nas costas, o Co.Nexo sustenta essa jornada em três pilares fundamentais: mentorias individualizadas para aprimorar ideias e fortalecer a gestão do negócio; networking para se conectar com outros empreendedores; e autoconhecimento para se posicionar da melhor forma no mercado."*

Lâmina 4: Dinâmica Interativa ("O que é necessário para uma boa gestão?")

"Agora quero fazer uma pergunta rápida para vocês: na opinião de vocês, o que é necessário para uma boa gestão? Convido todo mundo a apontar a câmera do celular para esse QR Code aqui na tela. Ele leva para uma página onde vocês podem mandar até quatro palavras. Mandem aí que, logo em seguida, vou projetar a nuvem com a resposta de todos vocês! Quem estiver sem celular pode mandar junto com um colega ao lado."

(Dica de palco: após 30–40 segundos, alterne para a tela do Mentimeter, leia as palavras maiores e faça a ponte para a Lâmina 5. Plano B: se o Wi-Fi/4G da plateia demorar, peça 3 palavras em voz alta no microfone e siga o fluxo.)

Lâmina 5: Transformação Operacional ("Do desconexo ao CONEXO")

*"Olhem só o que vocês acabaram de construir juntos: organização, clareza, acompanhamento... Tudo isso que vocês apontaram como essencial para uma boa gestão é exatamente o que o CONEXO.hub entrega.

Hoje, sem uma plataforma centralizada, a operação acaba ficando 'desconexa': informações espalhadas, diário de bordo fragmentado, agendamentos manuais em planilhas e falta de painéis de controle — o que no 1º semestre de 2026 se refletiu em 140 faltas e 46 evadidos na unidade. Com o CONEXO.hub, a gente sai do desconexo e entra em uma central que unifica os quatro perfis, com histórico vivo do empreendedor, agenda integrada e indicadores claros de performance, os famosos KPIs."*

Lâmina 6: Quatro tipos de perfis (passagem rápida — ~15s)

"E como essa base única funciona? Nós desenhamos a plataforma pensando nos quatro perfis que fazem o programa acontecer todos os dias: o Gestor, que acompanha indicadores estratégicos em tempo real; a Recepção, que organiza a grade e confirma presenças; o Mentor, que conduz o diário de bordo digital; e o Mentorado, que acompanha o próprio progresso na palma da mão."

Lâmina 7: Uma jornada acompanhada

*"Um dos maiores problemas em programas de capacitação é o aluno se sentir perdido entre uma etapa e outra e acabar desistindo. O CONEXO.hub amarra todas as pontas da jornada do empreendedor, desde o primeiro contato até a conclusão.

Tudo começa na inscrição. Após essa etapa, o aluno passa por uma mentoria inicial, onde é feito um diagnóstico que o direciona para uma trilha formativa adequada à maturidade do negócio. A partir daí, seguem as mentorias regulares, acompanhando passo a passo até o desenvolvimento contínuo desse mentorado. E nada se perde no meio do caminho."*

Lâmina 8: Max — o organizador do dia a dia (Perfil Recepção / Operação)

*"Para mostrar como a plataforma resolve as dores reais da rotina, trouxemos quatro personagens do dia a dia do programa. Começando pelo Max, que cuida da recepção e da organização: antes, ele perdia horas com fichas soltas e sofria com cadeiras vazias por causa de alunos que esqueciam o horário.

Com o CONEXO.hub, ele cadastra alunos novos sem papel, monta a grade em turnos de 4 horas evitando janelas ociosas e gera lembretes de 24 horas pelo WhatsApp com apenas um clique. Além disso, o sistema aplica automaticamente a regra de presença — se o aluno acumular 2 faltas (incluindo cancelamentos com menos de 24h) ou 3 remarcações, o sistema bloqueia novos agendamentos e sinaliza o desligamento, evitando horários ociosos que poderiam atender outros empreendedores."*

Lâmina 9: Aline — a mentora que acompanha cada aluno (Perfil Mentor)

*"Depois, temos a Aline, representando os mentores. O grande desafio de quem mentora vários negócios ao mesmo tempo é lembrar exatamente em que ponto cada empreendedor parou, sem se perder em pastas soltas ou anotações espalhadas.

Com o CONEXO.hub, ela tem um diário de bordo digital para cada empreendedor. Lá, ela registra rapidamente o diagnóstico, as orientações e as tarefas de cada encontro, responde às dúvidas que surgem entre uma sessão e outra, compartilha materiais e modelos de apoio e acompanha sua agenda de atendimentos."*

Lâmina 10: Arthur — o empreendedor que quer sair da informalidade (Perfil Mentorado)

*"Na ponta do atendimento, temos o Arthur, um empreendedor que busca sair da informalidade e estruturar seu negócio. Muitas vezes, o empreendedor desanima porque trava em uma tarefa no meio da semana e fica sozinho sem ter a quem recorrer.

Pelo celular, no próprio navegador, ele visualiza o dia e a hora do próximo encontro e confirma presença com um clique. Ele também acompanha seu saldo de faltas e remarcações para não correr risco de desligamento, consulta as tarefas que a mentora Aline passou e envia dúvidas direto na plataforma quando trava em algum passo, mantendo o contato ativo entre os encontros."*

Lâmina 11: Régis — o olhar de cima do programa (Perfil Gestor)

*"E fechando o ciclo, temos o Régis, que representa a gestão do programa. Sem dados centralizados, o gestor fica no escuro na hora de medir o real impacto do projeto ou prestar contas.

No CONEXO.hub, ele tem uma visão macro em um painel em tempo real: quantos MEIs foram formalizados, total de horas de mentoria executadas e taxas de assiduidade. Ele acompanha o funil desde a inscrição até a formalização, gerencia a fila de acompanhamento pós-ciclo de 30 e 60 dias e exporta relatórios em CSV prontos para prestar contas à diretoria."*

Lâmina 12: Expectativas com a plataforma

"Nossa expectativa com o CONEXO.hub vai muito além de digitalizar formulários. O objetivo é eliminar os gargalos que travam a operação, dar velocidade para a equipe, clareza de dados para o gestor saber exatamente quem está avançando ou precisando de apoio e aproximar o mentor do mentorado para que nenhuma dúvida vire motivo de desistência."

Lâmina 13: Os 3 pilares de impacto (01, 02 e 03)

"Consolidando tudo isso, o impacto do CONEXO.hub se apoia em três pilares: primeiro, organização e controle de agenda sem horários ociosos; segundo, histórico único e indicadores claros do início ao pós-ciclo; e terceiro, a expansão geográfica. Hoje, muitos empreendedores da região deixam de participar por causa da distância e do custo de deslocamento até a unidade. Com toda a jornada, o agendamento e o diário de bordo estruturados digitalmente, a plataforma abre caminho para levarmos mentorias online a empreendedores de outras cidades do Recôncavo que hoje não conseguem estar presencialmente aqui."

Lâmina 14: Encerramento ("SENAC Empreendedorismo — Gestão com visão integrada")

"Esse é o CONEXO.hub: juntos trabalhamos para impulsionar quem empreende em Santo Antônio de Jesus e em toda a nossa região. Muito obrigado pela atenção de todos, e agora vamos para a demonstração ao vivo do sistema! É contigo, Vitor."


