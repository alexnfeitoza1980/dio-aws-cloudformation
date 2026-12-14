# Infraestrutura automatizada com AWS CloudFormation

Este repositório reúne um exemplo prático e anotações de estudo sobre
Infraestrutura como Código (IaC) com AWS CloudFormation. O template provisiona
um bucket Amazon S3 privado com criptografia, versionamento e bloqueio de
acesso público.

> **Nota de estudo:** este material é uma base para acompanhar o laboratório.
> Complete as anotações com os pontos que você confirmar nas vídeo-aulas e
> registre os resultados da sua própria execução. O template não foi implantado
> na sua conta AWS.

## Objetivos

- Entender como declarar recursos AWS em um template.
- Criar, consultar e remover uma stack do CloudFormation.
- Registrar decisões, resultados e aprendizados da prática.
- Compartilhar o material em um repositório público no GitHub.

## Estrutura

```text
.
├── README.md
├── docs/
│   └── anotacoes.md
└── infra/
    └── bucket-s3.yaml
```

## Arquitetura do exemplo

O arquivo [`infra/bucket-s3.yaml`](infra/bucket-s3.yaml) declara:

- Um bucket S3 com nome gerado pela AWS, evitando colisões globais de nomes.
- Criptografia padrão no servidor com chaves gerenciadas pelo S3 (SSE-S3).
- Versionamento habilitado para manter versões de objetos.
- Bloqueio das quatro formas de acesso público ao bucket.
- Uma política que nega requisições sem transporte HTTPS.
- Saídas com o nome e o ARN do bucket criado.

O exemplo não cria usuários, roles, políticas de permissões de identidade,
recursos de rede ou endpoints públicos. O bloqueio de acesso público permanece
ativo.

## Pré-requisitos

- Uma conta AWS com permissões para criar e consultar recursos do CloudFormation
  e do S3.
- AWS CLI instalada e configurada com credenciais apropriadas, ou acesso ao
  Console AWS.
- Atenção à região selecionada: a stack e o bucket serão criados nela.

Recursos AWS podem gerar custos conforme uso, região e preços vigentes. Consulte
o [AWS Pricing Calculator](https://calculator.aws/) e os preços do Amazon S3
antes de implantar.

## Validar e implantar com AWS CLI

Na raiz deste repositório, valide primeiro a sintaxe do template (PowerShell):

```powershell
aws cloudformation validate-template --template-body file://infra/bucket-s3.yaml --region us-east-1
```

Crie a stack:

```powershell
aws cloudformation deploy --template-file infra/bucket-s3.yaml --stack-name dio-cloudformation-s3 --region us-east-1
```

Consulte o estado e os valores de saída:

```powershell
aws cloudformation describe-stacks --stack-name dio-cloudformation-s3 --region us-east-1 --query "Stacks[0].{Status:StackStatus,Outputs:Outputs}"
```

Substitua `us-east-1` pela região que escolheu. Se usar o Console, abra
**CloudFormation → Criar stack → Com novos recursos (padrão)**, carregue
`infra/bucket-s3.yaml`, informe um nome para a stack e revise as opções antes de
submetê-la.

## Remover os recursos

Antes de excluir a stack, esvazie o bucket. Como o versionamento está habilitado,
é necessário remover também as versões e os marcadores de exclusão; caso
contrário, o S3 pode impedir a exclusão do bucket. Faça isso somente se tiver
certeza de que os dados podem ser apagados.

Depois, exclua a stack:

```powershell
aws cloudformation delete-stack --stack-name dio-cloudformation-s3 --region us-east-1
```

Verifique a conclusão:

```powershell
aws cloudformation wait stack-delete-complete --stack-name dio-cloudformation-s3 --region us-east-1
```

## Registro da prática

Use [`docs/anotacoes.md`](docs/anotacoes.md) para registrar data, região,
resultado da validação e implantação, dificuldades e aprendizados. Não inclua
chaves de acesso, tokens, senhas, IDs de conta ou outros dados sensíveis no
repositório.

## Publicar no GitHub

1. Crie no GitHub um repositório **público** e vazio para este projeto.
2. Na pasta do projeto, inicialize o Git e envie os arquivos:

   ```bash
   git init
   git add README.md docs infra
   git commit -m "Documenta laboratório de AWS CloudFormation"
   git branch -M main
   git remote add origin https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git
   git push -u origin main
   ```

3. Substitua a URL de exemplo pelo endereço do seu repositório.
4. Revise o README no GitHub e envie o link na plataforma DIO junto com uma
   breve descrição do que você praticou.

## Referências

- [AWS CloudFormation — Guia do usuário](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [Amazon S3 — Guia do usuário](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Tutorial de CloudFormation citado no desafio (AWS Forecast)](https://docs.aws.amazon.com/pt_br/forecast/latest/dg/tutorial-cloudformation.html)
- [GitHub Quick Start da DIO](https://github.com/digitalinnovationone/github-quickstart)
- [Sintaxe básica de Markdown no GitHub](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
