# Controle de Entregas // Equipe

Mural de tarefas, aprovação de provas, placar por pontos e divisão de lucro do mês da equipe
(Joaquim, Pedro, Renan, Murilo). É um único `index.html` (HTML, CSS e JavaScript puro, sem build),
publicado no GitHub Pages e sincronizado em tempo real com o Supabase.

## Estrutura

| Arquivo      | Conteúdo |
|--------------|----------|
| `index.html` | App completo: estilos, interface e lógica (supabase-js v2 via CDN) |
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | Tornam o site instalável como app (PWA) e permitem abrir offline |
| `README.md`  | Este arquivo |

### Instalar como app no computador
Abra o site no Chrome ou no Edge e clique em **INSTALAR APP** (barra superior ou CONFIG), ou no ícone de instalar
da barra de endereço. O app ganha janela própria, atalho na área de trabalho e no menu Iniciar, e se atualiza sozinho
quando o site muda.

### Telas
- **MURAL DE TAREFAS**: faixas por setor (E SE ANIMADO `ESA`, ARQUIVO 03:14 `ARQ`, ROBLOX `RBX`) com as colunas
  DISPONIVEIS / EM ANDAMENTO / REVISAO / CONCLUIDAS. No celular, as colunas viram abas.
- **PLACAR & LUCROS**: lucro do mês, 40% fixos do Joaquim, pote de 60% rateado entre quem tem 30 pts ou mais,
  histórico de entregas com as provas e o botão COPIAR PLACAR. O admin pode ajustar os pontos de cada membro
  (somar, subtrair ou definir o total); cada ajuste fica registrado com motivo e pode ser desfeito.
- **APROVACAO ADMIN**: fila de revisão (aprovar, pedir ajuste, reprovar e reabrir) e lançamento manual.
- **CONFIG**: fechar o mês (snapshot imutável), meses anteriores, troca de PINs e backup em JSON.

### Regra de divisão
```
Joaquim      = lucro * 40%
elegíveis    = membros com pts >= 30 no ciclo
valor_membro = (pts_membro / soma_pts_elegiveis) * (lucro * 60%)
pct_do_total = (pts_membro / soma_pts_elegiveis) * 60
```
Se ninguém chegar a 30 pts, o pote de 60% fica **RETIDO NO CAIXA**.
Exemplo: R$ 4.000 com 45 / 35 / 20 pts dá Joaquim R$ 1.600, Pedro R$ 1.350 (33,75%), Renan R$ 1.050 (26,25%) e Murilo R$ 0.

## Backend (Supabase)
- Tabelas: `app_settings`, `team_members`, `tasks`, `monthly_cycles`, `point_adjustments` (RLS ativo em todas).
- O navegador só **lê** `tasks`, `app_settings` e `monthly_cycles`. `team_members` não é legível pela API.
- Toda escrita passa por funções RPC que validam o PIN no servidor: `verify_pin`, `claim_task` (trava atômica),
  `submit_proof`, `release_task`, `create_task_with_code`, `admin_review_task`, `admin_manual_entry`,
  `admin_update_task`, `admin_delete_task`, `admin_update_profit`, `admin_close_cycle`, `update_member_pin`,
  `admin_import_backup`, `admin_adjust_points`, `admin_delete_adjustment`, `admin_import_adjustments`, `compute_split`.
- PINs guardados como SHA-256 com salt. Cinco tentativas erradas bloqueiam o perfil por 5 minutos.
- Storage: bucket público `provas` (até 2 MB, JPEG/PNG/WEBP). Os prints são comprimidos no navegador
  (largura máxima de 800 px, JPEG 0.7) antes do envio.
- Realtime: `tasks`, `app_settings`, `monthly_cycles` e `point_adjustments` publicados em `supabase_realtime`.
- Pontos do ciclo = tarefas concluídas + ajustes manuais do admin (nunca abaixo de zero).

## Segurança
- O `index.html` contém apenas a Project URL e a chave **publishable** (pública por definição).
  Nenhuma `service_role`, senha de banco ou PIN fica no código.
- Todo texto vindo do banco é escapado antes de ir para a tela, e links de prova só são aceitos com `http://` ou `https://`.
- Sem internet, o app mostra o último estado salvo no `localStorage` (`[OFFLINE: CACHE LOCAL]`) e bloqueia as ações.
