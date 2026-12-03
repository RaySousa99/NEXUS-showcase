# N.E.X.U.S. — Assistente de IA Pessoal

> Inteligência artificial pessoal com voz contínua, memória, visão computacional e automação para Windows e Android.

🔒 **Código-fonte proprietário.** Este repositório é uma vitrine do projeto. O código fica em repositório privado e o produto será oferecido por assinatura.

![N.E.X.U.S. — esfera de favos hexagonais com plasma laranja](assets/nexus-banner.png)

<sub>Arte conceitual da esfera, identidade visual do N.E.X.U.S. Versão animada em desenvolvimento.</sub>

## O que é

O N.E.X.U.S. é um assistente pessoal inspirado no J.A.R.V.I.S., construído com tecnologias reais. Ele conversa por voz sem precisar de botões, lembra do que importa, enxerga quando autorizado e executa tarefas no computador e no celular com permissões e auditoria.

## Destaques

- Palavra de ativação local e conversa contínua com interrupção natural
- Memória pessoal editável pelo usuário
- IA híbrida: modelos de nuvem e locais, trocáveis
- Funciona offline com recursos locais
- Esfera visual de favos hexagonais e plasma que reage à voz
- Segurança por níveis de permissão e log de auditoria

## Arquitetura (alto nível)

```
Interfaces   →  Voz · Esfera · App Android · Texto
Orquestrador →  contexto, diálogo, decisão, permissões
Serviços     →  Memória · Roteador de IA · Ferramentas · Visão · Agenda
Adaptadores  →  Nuvem (Claude, OpenAI) · Local (Ollama) · Windows · Sync
```

## Tecnologias

Python · FastAPI · faster-whisper · openWakeWord · Piper TTS · Ollama · SQLite + busca vetorial · Tauri · Three.js/WebGL · Kotlin · Jetpack Compose · Supabase · Tailscale · GitHub Actions

## Roadmap

- [ ] Fase 0 — Fundação
- [ ] Fase 1 — MVP de voz no PC
- [ ] Fase 2 — Memória e ferramentas
- [ ] Fase 3 — Esfera completa e modo offline
- [ ] Fase 4 — App Android
- [ ] Fase 5 — Visão computacional e recursos avançados

## Autor

**José Rai Sousa Leite (Ray Sousa)** — desenvolvedor independente
GitHub: [@RaySousa99](https://github.com/RaySousa99) · E-mail: raysousaml@gmail.com

© 2026 Ray Sousa. Todos os direitos reservados.
