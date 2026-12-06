# Revisão geral — Hoje Há Jogo (06/12/2026)

## Como foi feita (sem ler o código mil vezes)
1. Mapa do código: lista de componentes e tamanhos (1 comando).
2. Pesquisas dirigidas: erros engolidos, chamadas sem tratamento, armazenamento local, carregamento.
3. Supabase: avisos de segurança + verificação manual dos 3 pontos suspeitos (palavras-passe, equipas, apagar grupo).
4. Números reais: funil dos últimos 30 dias e grupos.
5. Ecrãs: capturas novas em telemóvel (entrada, criar jogo) + capturas já feitas da app por dentro.

## Números que guiam as prioridades (últimos 30 dias)
| Passo | Pessoas |
|---|---|
| Chegaram ao site (sem conta) | 298 |
| Viram a demonstração | 20 |
| Tocaram em "Criar jogo" | 21 |
| Passaram ao passo 2 | 9 |
| Criaram grupo | 5 |
| Grupos que chegaram a ter 4+ pessoas (fora o teu) | **0** |

O problema n.º 1 não é técnico: **quem cria um jogo não traz o grupo**. Só o teu grupo (31 membros) está vivo.

---

## 1. Produto e crescimento

### 🔴 Crítico / alto impacto
| O que mudar | Porquê | Impacto |
|---|---|---|
| **Ecrã final de "criar jogo" = convidar.** Depois de criar, um só ecrã: "Agora manda isto ao grupo" com o botão de partilhar (mensagem + link prontos) e uma pré-visualização do que os amigos vão ver. | 0 de 5 grupos novos trouxe gente. O passo mais importante está misturado com outros (pagamento, dia, etc.). | É o único número que importa agora: grupos com 4+ pessoas. |
| **Entrar num grupo sem criar conta à cabeça.** Quem abre o link do convite responde "Vou / Não vou" só com o nome; a conta (utilizador e palavra-passe) fica para depois. | Pedir conta a 12 amigos para responder a um jogo é a maior barreira para um grupo novo arrancar. O José Tomás é o exemplo: não quis instalar. | Mais respostas logo na 1.ª semana de um grupo novo. |
| **Retirar "Reforços perto de ti" da página inicial.** | Promete a Zona, que escondemos por ninguém usar. | Evita prometer o que não existe. |

### 🟡 Melhoria importante
| O que mudar | Porquê | Impacto |
|---|---|---|
| Demonstração mais visível (hoje só 20 de 298 a veem). Pôr a demonstração a correr na própria página, sem clique. | É o que mostra o valor em 10 segundos. | Mais pessoas a perceber a app antes de sair. |
| Mostrar o Apito Final / resumo na página inicial como exemplo. | Foi o que teve melhor reação no teu grupo. É diferenciador face a Spond e afins. | Página inicial mais apelativa. |
| Lembrete automático ao admin no dia do jogo se houver poucos confirmados ("faltam 4, lembra a malta"). | Hoje o admin tem de se lembrar sozinho. | Menos jogos com falta de gente. |

### 🟢 Nice-to-have
- Época / temporada com prémios no fim (melhor marcador de vitórias, mais presenças, MVP do ano).
- Exportar contas do mealheiro (PDF/imagem) para o tesoureiro partilhar.

---

## 2. Experiência de utilização (UX)

### 🔴 Crítico
| O que mudar | Porquê | Impacto |
|---|---|---|
| ~~**Erros silenciosos.**~~ **Verificado em 06/12: menos grave do que parecia.** Os 25 "erros ignorados" são inofensivos (preferências do browser, partilha cancelada). Confirmar presença, adicionar convidado e trocar lugares já avisam e voltam atrás se falhar. Corrigido: remover convidado. Falta: o fecho manual do jogo (8 gravações seguidas sem verificação) → resolve-se com o ponto "Fecho do jogo só no servidor". | — | — |

### 🟡 Melhoria importante
| O que mudar | Porquê | Impacto |
|---|---|---|
| Criar jogo: o botão é verde e na página inicial é dourado. Uniformizar a cor da ação principal. | Duas cores para "a ação principal" confunde. | Interface mais coerente. |
| Admin tem muitas ações espalhadas (fechar jogo, reiniciar, mudar data, equipas, tesoureiro, crónica…). Agrupar num "Painel do jogo" por momentos: **antes / durante / depois**. | Hoje é preciso saber onde está cada coisa. | Outros admins (não tu) conseguem usar a app sem ajuda. |
| Mensagens de "sem dados" (histórico vazio, sem MVP, grupo novo) com uma ação ao lado ("convida o grupo", "marca o primeiro jogo"). | Ecrãs vazios num grupo novo parecem app morta. | Grupos novos sabem o que fazer a seguir. |

### 🟢 Polimento
- Texto do botão de partilha consistente em todo o lado ("Partilhar no WhatsApp").
- Confirmar com vibração curta no telemóvel quando se toca em "Vou".

---

## 3. Técnico (arquitetura, segurança, desempenho)

### ✅ Está bem
- **Segurança da base de dados:** palavras-passe encriptadas e ilegíveis de fora; regras por grupo; só o admin muda equipas, apaga grupos, etc. Os avisos do Supabase são, na prática, funções que existem de propósito e já verificam permissões.
- Fecho automático dos jogos robusto (repete leituras, não duplica, regista erros).
- Atualização automática da app no telemóvel (feita esta semana).

### 🔴 Crítico
| O que mudar | Porquê | Impacto |
|---|---|---|
| **Testes automáticos no repositório.** Os testes que fizemos (convites, listas, datas, avisos…) estavam numa pasta temporária e **perderam-se** com o reinício do servidor. | Sem testes guardados, cada mudança pode partir algo que já funcionava (como o fecho duplo). | Mudanças mais seguras e mais baratas de verificar. |

### 🟡 Melhoria importante
| O que mudar | Porquê | Impacto |
|---|---|---|
| **Partir o ficheiro único** (7 600 linhas; o componente principal tem 1 184 linhas e 35 estados) em ficheiros por ecrã. Fazer aos poucos, quando se mexe em cada ecrã. | Cada alteração obriga a navegar num ficheiro gigante → mais lento e mais caro em créditos. | Manutenção mais rápida e barata. |
| A lógica de fechar o jogo existe **duas vezes** (na app e no servidor) e já divergiu (equipas não eram gravadas no servidor). Deixar só no servidor; o botão do admin só pede ao servidor para fechar. | Duas cópias = bugs como o de 02/12. | Uma só fonte de verdade. |
| App carrega ~200 KB (comprimido) de uma vez. Carregar Finanças, Stats e o Jornal só quando se abrem. | Abre mais rápido em rede móvel fraca. | Arranque mais rápido. |
| Limpar o que ficou: funções `teste-push` e `apito-cronica` (sem uso), código da Zona escondida, grupo "Teste Avisos" e contas de teste. | Lixo confunde e pode ser chamado por engano. | Projeto mais limpo. |

### 🟢 Nice-to-have
- Registar erros da app num sítio (ex.: tabela de erros) para eu os ver na verificação diária.

---

## 4. Visual (UI)

### ✅ Está bem
- Identidade forte e coerente (preto, dourado, Bebas Neue), boa leitura no telemóvel.
- Os ecrãs novos (histórico, resumo, Apito Final) elevaram o nível.

### 🟡 Melhoria importante
| O que mudar | Porquê | Impacto |
|---|---|---|
| Cores das ações: dourado = ação principal; verde = só para "Vou / pago / confirmado". Hoje o verde aparece também em botões principais (criar jogo, partilhar). | Mistura de significados. | Leitura mais imediata. |
| Página inicial: os 6 cartões de funcionalidades são todos iguais e com ícones pequenos. Trocar por 3 blocos com imagens reais da app (lista, resumo, jornal). | Mostrar vale mais que descrever. | Mais conversão no site. |
| Muitos estilos escritos à mão em cada botão (tamanhos e cantos ligeiramente diferentes). Criar 3–4 estilos de botão e usá-los em todo o lado. | Pequenas diferenças acumulam-se. | Aspeto mais profissional. |

### 🟢 Polimento
- Animação curta ao revelar equipas e ao sair o MVP.

---

## Plano proposto (por ordem)
1. **Testes guardados no repositório** (base para tudo o resto) — 1 sessão.
2. **Crescimento:** ecrã "convida o grupo" no fim de criar + responder sem conta via link — 2 sessões. *(precisa do teu OK: muda como se entra num grupo)*
3. **Erros visíveis** quando uma gravação falha — 1 sessão.
4. **Limpeza** (funções sem uso, Zona, dados de teste) — rápido.
5. **Fecho do jogo só no servidor** — 1 sessão.
6. **Visual:** cores das ações + botões uniformes + página inicial com imagens reais — 1–2 sessões, sempre com antes/depois.
7. Partir o ficheiro aos poucos, à medida que se mexe em cada ecrã.
