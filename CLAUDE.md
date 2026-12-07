# Pauta da Semana: processo de trabalho

> **"A grande planilha"** (apelido: **AGP**) é o artefato da redação no claude.ai (o editor passa o link no chat), com escala, frilas, pedidos e a aba Pauta; a pauta de cada dia fica em `pauta/AAAA-MM-DD` (campos `data`, `texto`, `textoEm`, `textoOrigem`; preservar os demais, como `passagem`).
> **A partir de dezembro/2026 a pauta é publicada nos artefatos do claude.ai, não mais no GitHub.** **Período de testes (até o editor avisar que terminou): publicar sempre nos dois, na AGP e no artefato "Pauta da Semana"; correção feita num deve ser repetida no outro.** Artefato "Pauta da Semana" (página com banco próprio:
> coleção `dias`, um documento por data com o campo `texto`, e o documento `config/semana` com `datas`, `pessoas` e `geradoEm`).
> Publicar = gravar esses documentos com a ferramenta de banco do artefato. A página do GitHub abaixo sai do ar no fim da semana de 30/11 a 7/12.

Este repositório publica a pauta diária da editoria de esporte numa página cifrada (GitHub Pages).
O repositório é **público**: nada legível entra aqui. Sem nomes da equipe, sem textos de pauta, sem a planilha.
Nomes e textos só existem cifrados (`data.js`, `entrada/`, `pedidos/`, `propostas/`) ou fora do repositório.

## Rotina semanal (combinada com o editor-chefe)

1. **O editor manda a planilha da semana no chat** (escala, eventos, frilas, orientações por dia; às vezes o planejamento).
2. **Montar a semana de segunda a segunda.** A semana nova substitui a anterior inteira.
   Se o editor pedir para não refazer um dia (por exemplo, o dia de hoje), copiar esse dia exatamente como está publicado.
3. **Antes de publicar, tirar as dúvidas com o editor no chat, no formato pergunta e resposta, uma pergunta por vez.**
   - Só as dúvidas que mudam a pauta. O resto se resolve pelas regras e vai marcado como A CONFIRMAR.
   - Cada pergunta: contexto curto (o que a planilha diz e onde não bate), uma proposta com recomendação e a pergunta direta no fim.
   - Numerar ("Pergunta 2 de 6") para o editor saber quanto falta.
   - Ao receber a resposta, confirmar em poucas linhas o que ficou decidido e já emendar a próxima pergunta.
   - Se a resposta do editor tiver uma conta que não fecha (duas pessoas no mesmo jogo, um jogo sem ninguém), apontar antes de seguir.
4. **Validar a escala:** todo nome com tarefa precisa estar na escala daquele dia, no horário. Quem não está entra só com
   "fora da escala", "A CONFIRMAR" ou "por orientação do editor", e com alerta no topo do dia. Exceção: colunistas.
5. **Testar a página** com uma senha de teste (as abas abrem, as seções aparecem na ordem, sem erros).
6. **Publicar** com `python scripts/enviar_semana.py textos.json pessoas.txt` e push de `entrada/`.
   O Action "Publicar semana" gera o `data.js` (segredos da chave privada e da senha). Conferir que o Action terminou com sucesso.
7. **Operações sem reescrever a semana:** `--ops` com `remover` (tirar dias), `limpar` (tirar horários de pessoas e A CONFIRMAR de colunistas, por regra) e `colunistas` (nomes).
8. **Ajustes pontuais depois de publicado** (uma frase, um nome): usar `--trocas`, que troca só o trecho exato e preserva
   as correções feitas pela página. Antes, olhar no `git log` se há pedido ou proposta pendente de algum dia; não mexer nesse dia.

## Regras de conteúdo (além da skill editor-de-pauta-uol)

- Nunca inventar disponibilidade, horário, função nem nome. Nome sem sobrenome ou ambíguo vira A CONFIRMAR, sem dedução.
- **Nunca escrever o horário de trabalho das pessoas na pauta** (é controle interno). Turnos viram Abertura/Meio/Fechamento ou Manhã/Tarde e Tarde/Noite. Horários de jogos e eventos continuam.
- **Colunistas não entram na escala e trabalham sempre que citados.** Não marcar "fora da escala" nem A CONFIRMAR, e não perguntar.
- Não escrever na pauta o motivo de folga ou afastamento (saúde, por exemplo). Basta "de folga" ou "de férias".
- Pessoa listada com horário e também em FOLGAS: tratar como folga e perguntar ao editor se pesar no dia.
- Frila sem horário: considerar abre 8h-16h e fecha 16h-00h só para alocar (não escrever). Sem função: FUNÇÃO DO FRILA A CONFIRMAR.
- Fim de semana: sem Evento do Dia com equipe dedicada, salvo jogo dos grupos 1 e 2, final, ou decisão do editor.
- Dia sem clube dos grupos 1 a 3: propor (não impor) o evento do dia e perguntar.
- Conferir conflitos de horário: tarefa antes do início do turno, evento depois do fim, a mesma pessoa em duas coisas simultâneas.
- **Quem está in loco nunca faz saída de campo.** Saída de campo (e coletiva pela transmissão) é sempre da redação. In loco fica com relato, zona mista e bastidor.
- Orientação do editor vence a regra da skill. Registrar o critério como "decisão editorial".
- Não usar dois-pontos no horário que abre o evento do dia (ex.: "10h - Abertura da venda"), para a página destacá-lo.

## Arquivos

- `index.html`: a página (senha, abas, busca por pessoa, correções com revisão).
- `gerar.html`: alternativa manual para cifrar a semana no navegador.
- `scripts/enviar_semana.py`: cifra a semana (ou trocas) com `chave-publica.pem` para `entrada/`.
- `scripts/importar_semana.py`: roda no Action; gera o `data.js` mantendo o sal (quem está logado não perde a sessão).
- `scripts/acao.py` e `corrigir.py`: aplicam correções pedidas pela página (Claude Haiku) e devolvem proposta para revisão.
- `pessoas.txt` e os textos da semana ficam fora do repositório (`.gitignore`).
