# BLÜM interceptor

Jogo arcade 2D em um único arquivo HTML (`BLUM_interceptor_v2.html`), com renderização em `canvas`, áudio via WebAudio e suporte a teclado/touch.

## Visão geral

O projeto atualmente é **single-file** e contém no mesmo arquivo:
- estrutura HTML;
- estilos CSS;
- lógica completa de jogo (estado, loop, física, colisão, IA, HUD);
- assets embutidos (sprites em base64) + carga de imagens externas de boss.

## Como executar

Como é um arquivo estático, você pode abrir diretamente no navegador ou servir localmente:

```bash
python3 -m http.server 8000
```

Depois abra `http://localhost:8000/BLUM_interceptor_v2.html`.

## Controles

- **Mover:** `WASD` / setas
- **Atirar:** `Espaço`
- **Charge:** segurar `Espaço`
- **Pausar:** `P`
- **Reiniciar:** `Enter` (em game over / vitória)
- **Mobile:** arrastar e toque

## Documentação para evolução

Para planejamento técnico e melhorias prioritárias, consulte:

- [`docs/PLANO_MELHORIAS.md`](docs/PLANO_MELHORIAS.md)

Esse documento consolida 5 melhorias de maior impacto para evolução, manutenção e escalabilidade futura.
