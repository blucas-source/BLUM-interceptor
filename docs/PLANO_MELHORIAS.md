# Plano de melhorias técnicas (futuro)

Este documento registra um diagnóstico do código atual e define **5 melhorias prioritárias** para evolução do projeto.

## Diagnóstico resumido do estado atual

O jogo está funcional, porém com alguns riscos de manutenção por estar concentrado em um único arquivo com múltiplas responsabilidades:

- HTML/CSS/JS no mesmo arquivo.
- Estado global compartilhado por muitos sistemas.
- Regras e números de balanceamento espalhados em literais.
- Alto acoplamento entre renderização, física, input, áudio e fluxo de fases.
- Ausência de pipeline de testes automatizados.

---

## 1) Modularizar o jogo em múltiplos arquivos

### Problema
A lógica inteira no `BLUM_interceptor_v2.html` aumenta custo de manutenção e dificulta onboarding.

### Melhoria proposta
Separar em módulos ES:

- `src/core/` (loop, utilitários, estado)
- `src/systems/` (input, áudio, colisão, spawner, checkpoints)
- `src/entities/` (player, enemy, boss, bullet, powerup)
- `src/render/` (cave, hud, overlays, sprites)
- `src/config/` (constantes de gameplay)

### Benefícios
- redução de acoplamento;
- revisão de código mais simples;
- base pronta para testes unitários por módulo.

### Critério de pronto
- HTML apenas com estrutura mínima e carregamento de `main.js`;
- sem regressão de jogabilidade.

---

## 2) Centralizar configurações de gameplay e assets

### Problema
HP, timers, velocidade e valores de spawn estão hardcoded em múltiplos pontos.

### Melhoria proposta
Criar `src/config/game-config.js` e `src/config/assets.js` com:

- parâmetros de balanceamento por fase/nível;
- caminhos e fallback de sprites;
- limites de dificuldade.

### Benefícios
- tunning de gameplay sem editar lógica de sistemas;
- facilita variações de modo de jogo;
- evita inconsistências de balanceamento.

### Critério de pronto
- todos os “magic numbers” críticos migrados para configuração;
- sistemas consumindo apenas objeto de config.

---

## 3) Introduzir persistência de progresso e recordes

### Problema
Não há persistência de estado entre sessões (high score, volume, preferências).

### Melhoria proposta
Adicionar camada `save/load` com `localStorage`:

- maior pontuação;
- preferências (som ligado/desligado, sensibilidade touch);
- último nível desbloqueado (se desejar progressão).

### Benefícios
- melhora retenção de jogadores;
- reduz fricção de uso;
- base para futuras mecânicas meta.

### Critério de pronto
- dados carregados na inicialização e salvos em eventos relevantes;
- fallback robusto quando `localStorage` indisponível.

---

## 4) Melhorar observabilidade e tratamento de erros de assets

### Problema
Carregamento de imagens e fluxos críticos têm pouco rastreamento operacional.

### Melhoria proposta
Criar utilitários de telemetria leve (sem backend inicialmente):

- logger padronizado (níveis: debug/info/warn/error);
- métricas locais de FPS médio e frames lentos;
- logs explícitos de falha de asset com fallback visual.

### Benefícios
- diagnóstico mais rápido de bugs de performance e carregamento;
- suporte melhor para manutenção pós-release.

### Critério de pronto
- painel de debug opcional via flag (`DEBUG=true`);
- erros de assets sem “falhas silenciosas”.

---

## 5) Criar base de qualidade: lint + testes automatizados

### Problema
Sem validação automática, mudanças futuras podem gerar regressões difíceis de detectar.

### Melhoria proposta
Configurar:

- `eslint` + `prettier`;
- testes unitários (ex.: utilitários de colisão e progressão);
- smoke test de loop principal com ambiente headless.

### Benefícios
- previsibilidade em refactors;
- maior confiança para evoluir mecânicas;
- melhor colaboração.

### Critério de pronto
- comando único de validação local (ex.: `npm run check`);
- execução em CI (GitHub Actions).

---

## Roadmap sugerido (ordem)

1. **Modularização** (base estrutural)
2. **Config centralizada** (manutenibilidade de gameplay)
3. **Lint + testes** (segurança de evolução)
4. **Persistência local** (valor para usuário)
5. **Observabilidade/debug** (operação e troubleshooting)

## Riscos e mitigação

- **Risco:** refactor quebrar balanceamento.
  - **Mitigação:** snapshots de parâmetros e testes de regressão de utilitários.
- **Risco:** aumento inicial de complexidade de build.
  - **Mitigação:** iniciar com módulos nativos ES sem bundler no primeiro passo.

## Definição de sucesso (90 dias)

- Tempo médio para implementar feature simples reduzido em ~30%.
- Zero regressões críticas sem detecção prévia em check automatizado.
- Melhorias perceptíveis em estabilidade (menos bugs de runtime).
