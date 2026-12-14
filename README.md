# New Habits

Jogo de vida gamificado, inspirado no protocolo de reset do Dan Koe: hábitos diários fixos, desafios semanais, metas do mês e do ano, conquistas, loja de recompensas e um bichinho virtual (o **Ciclo**, versão chibi da Cyclical Entity do @occulted) que evolui conforme você sobe de nível.

## Rodar

É uma página só (`index.html`), sem build.

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

**Onde os dados ficam**

| Onde roda | Banco de dados |
| --- | --- |
| Artifact no claude.ai | `window.claude.use("db")`, sincronizado na conta, só o dono lê e escreve |
| Local / Vercel / qualquer host | `localStorage` do navegador (função `localDB()`), carregando `data/seed.json` na primeira vez |

Para recomeçar do zero no modo local: `localStorage.removeItem('meujogo-db')` no console.

## Estrutura

```
index.html                       app inteiro (HTML + CSS + JS)
data/seed.json                   missões, metas, recompensas e textos atuais
assets/pet/                      arte do bichinho (PNGs com fundo transparente, GLBs)
assets/pet/placeholder-sheet.png placeholder vetorial: 5 fases x 3 humores
CLAUDE.md                        contexto para o Claude Code
```

## Mecânicas

- **Dia vencido:** hábito diário de arte + hábito diário de dinheiro no mesmo dia. Conta a sequência.
- **XP:** cada missão concluída soma os pontos dela; 200 XP por nível.
- **Bichinho:** Ovo (nível 1), Filhote (3), Pequeno (6), Jovem (10), Ascendido (15). Humor: feliz (dia vencido), normal, cansado (ontem não venceu e hoje ainda não pontuou).
- **Loja:** gastar pontos em descanso e prazer sem culpa.
- **Lembrete de entrada:** uma vez por dia, mostra o anti-eu, o propósito do app e a visão.

## Próximos passos

- Trocar o placeholder pelas ilustrações chibi geradas no Higgsfield (PNG transparente por fase), via `meta.petArt[0..4]`.
- Modelo 3D do bichinho (Meshy via Higgsfield) exibido com `<model-viewer>` e versão para impressão em resina.
- Notificações/lembretes diários.
- Histórico e gráficos por área (arte, dinheiro, corpo).
