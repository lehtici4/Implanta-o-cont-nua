# Implantação contínua

Prática da aula de 14/05/2026 de DevSecOps (PUCPR). O objetivo era fazer o GitHub Actions aplicar um Deployment no Kubernetes sozinho, usando um runner self-hosted.

## Como funciona

- O runner do GitHub Actions roda dentro de um Codespace que já tem acesso ao cluster pelo `kubectl`. Ele se registra no repositório como `self-hosted`.
- O workflow `.github/workflows/implantacao.yaml` faz checkout, roda `kubectl apply -f deployment.yaml`, espera o rollout terminar e lista os pods.
- O `deployment.yaml` sobe 3 réplicas de um nginx.

O workflow é disparado manualmente (`workflow_dispatch`). Como o runner é um Codespace que nem sempre está ligado, um gatilho de push deixaria jobs parados na fila.

![runner conectado](docs/runner-conectado.png)
![runner registrado no repositório](docs/runner-self-hosted.png)

## O que deu errado na primeira vez

A primeira execução nem começou:

![erro no workflow](docs/erro-workflow.png)

`A mapping was not expected` na linha 12. Eu tinha escrito os steps um embaixo do outro, sem o `-` que marca o início de cada item da lista. Pro YAML, aquilo virou um único objeto com chaves repetidas (`name` e `run` duas vezes), e não uma lista de steps. A correção foi separar cada step com `-`.

Revisando depois, achei mais dois problemas que iam aparecer assim que o workflow passasse:

- **Labels diferentes.** O `selector.matchLabels` procurava `aula: 14-05`, mas o template do pod tinha `app: 14-05`. O Kubernetes recusa um Deployment cujo seletor não bate com os labels dos próprios pods. Agora os dois usam `aula: "14-05"`.
- **`nginx:latest`.** Com `latest`, dois deploys do mesmo arquivo podem subir versões diferentes. Fixei em `nginx:1.27-alpine` e coloquei limites de CPU e memória no container.

Também acrescentei o `kubectl rollout status`: sem ele, o job terminava verde logo depois do `apply`, mesmo se os pods não subissem.

## Rodando

```bash
# no codespace, dentro da pasta do runner
./run.sh
```

Depois é só ir em Actions → Implantação → Run workflow.
