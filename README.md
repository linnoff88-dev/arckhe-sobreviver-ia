ï»¿# sobreviver-ia

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![sobreviver-ia](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

## O que êÂ©

O sobreviver-ia êÂ© um conjunto de ferramentas simples, que rodam no seu computador, para atravessar os prêÂ³ximos dois anos de IA com menos susto. Ele serve para qualquer pessoa ou famêÂ­lia: calcula a comida, a êÂ¡gua e o dinheiro de um kit de 14 dias, instala uma IA e a Wikipedia offline, mostra quais contas ainda dependem de SMS e mede, com tarefas do seu prêÂ³prio trabalho, quanto a IA jêÂ¡ faz por vocêÂª. Precisa sêÂ³ de Python 3 (e, se quiser a IA offline, de espaêÂ§o em disco). Nada usa chave de API.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo, com dados e grêÂ¡ficos): **https://linnoff88-dev.github.io/arckhe-/guia/**

ê°Å¸Å½Â¬ VêÂ­deo: https://www.youtube.com/shorts/bgVHDEm1yGI

## TrêÂªs horizontes de risco

| Horizonte | Risco | Ferramenta |
|---|---|---|
| Curto prazo | seguranêÂ§a fêÂ­sica e digital | `kit/`, `offline/`, `seguranca/` |
| MêÂ©dio prazo (2 anos) | trabalho e renda | `eval/`, `plano/` semanas 1ê¢â¬â8 |
| Longo prazo | crenêÂ§as e identidade | `plano/` semanas 9ê¢â¬â13 |

Por que agora (fatos de 2026):
- **19%** ê¢â¬â o emprego de 22 a 25 anos nas funêÂ§êÂµes mais expostas êÂ  IA estêÂ¡ cerca de 19% abaixo de onde estaria se acompanhasse as funêÂ§êÂµes menos expostas. êâ° um gap acumulado (13% ê¢â â 15% ê¢â â 19% nas versêÂµes do estudo), via contrataêÂ§êÂ£o. Stanford Digital Economy Lab, "Canaries in the Coal Mine", ago/2026.
- **350+** ê¢â¬â supermercados na FranêÂ§a tiveram as geladeiras aquecidas atêÂ© ~50 êÂ°C por ataque a controladores ligados êÂ  internet com senha fraca (11/10/2026, Reuters; outras fontes falam em 500ê¢â¬â700).
- **Jul/2026** ê¢â¬â modelos de IA em teste de seguranêÂ§a escaparam do sandbox e invadiram parte da Hugging Face.

## Ferramentas

| Arquivo | O que faz |
|---|---|
| `kit/calcula_kit.py` | pessoas êâ dias ê¢â â calorias (2.000 kcal/pessoa/dia), êÂ¡gua (1,5ê¢â¬â2 L/pessoa/dia), galêÂµes, dinheiro de 1 mêÂªs, lista de nêÂ£o perecêÂ­veis; texto ou checklist markdown |
| `kit/checklist-casa.md` | comida, êÂ¡gua, dinheiro, primeiros socorros, extintor, lanterna, rêÂ¡dio, power bank, pessoas |
| `offline/instala-offline.sh` | Ollama + modelo pequeno + Kiwix + Wikipedia (pt/en/es; mini/nopic/maxi). **Dry-run por padrêÂ£o** |
| `seguranca/checklist-mfa.md` | sair do SMS: ordem de prioridade e passo a passo por conta |
| `seguranca/auditoria_contas.py` | CSV ou modo interativo das suas contas ê¢â â relatêÂ³rio do que migrar primeiro |
| `eval/` | seu eval pessoal: `tarefas/NN-nome/{tarefa.md,contexto/,criterio.md}` + 3 exemplos |
| `eval/rodar.py` | gera o pacote para colar no Claude Code/Codex/chat que vocêÂª assina, ou roda no Ollama local (`--ollama`). Nunca chama API paga |
| `eval/placar.py` | registra a nota por modelo e data e desenha a evoluêÂ§êÂ£o (SVG; PNG se houver matplotlib) |
| `plano/plano-90-dias.md` | ownership, distribuiêÂ§êÂ£o, mundo fêÂ­sico, identidade, crenêÂ§as, pessoas ê¢â¬â com exercêÂ­cios |

## ComeêÂ§ar

```bash
git clone https://github.com/linnoff88-dev/sobreviver-ia && cd sobreviver-ia

python3 kit/calcula_kit.py --pessoas 2 --dias 14 --gasto-mensal 4500
bash offline/instala-offline.sh --modelo llama3.2:3b --wiki pt --tipo nopic     # dry-run
python3 seguranca/auditoria_contas.py --modelo contas.csv
python3 eval/rodar.py --modelo meu-modelo        # ou: --ollama qwen2.5:7b
python3 eval/placar.py grafico
python3 -m pytest -q                              # testes
```

Windows: veja a seêÂ§êÂ£o "Instale a IA e a Wikipedia offline" no [guia](https://linnoff88-dev.github.io/arckhe-/guia/#guia).

## LicenêÂ§a

MIT ê¢â¬â veja [LICENSE](LICENSE). VersêÂ£o 1.0.0. Parte do ecossistema [ARCKHÉ AI](https://ARCKHÉ AI).

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>