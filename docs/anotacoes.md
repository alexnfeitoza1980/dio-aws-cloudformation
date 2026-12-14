# Anotações da prática

Preencha esta página com o que você observou e executou. Evite registrar
credenciais, tokens, senhas, IDs de conta ou outros dados sensíveis.

## Registro da sessão

- **Data:**
- **Região AWS usada:**
- **Validação do template:** (comando ou etapa no Console e resultado)
- **Implantação da stack:** (nome e resultado; não inclua identificadores sensíveis)
- **Remoção da stack:** (resultado)

## Conceitos estudados

- **Infraestrutura como Código (IaC):** descrever e provisionar infraestrutura
  por meio de arquivos versionáveis e revisáveis.
- **Template:** documento que declara recursos, parâmetros, mapeamentos,
  condições, saídas e outras configurações reconhecidas pelo CloudFormation.
- **Stack:** conjunto de recursos gerenciado pelo CloudFormation a partir de um
  template. Atualizações e exclusões da stack afetam os recursos associados.
- **`Resources`:** seção em que os recursos AWS a serem gerenciados são
  declarados.
- **`Outputs`:** seção que publica valores úteis do resultado da implantação,
  como o nome ou ARN de um recurso.
- **`!Ref` e `!GetAtt`:** funções intrínsecas usadas para referenciar,
  respectivamente, um recurso/parâmetro e um atributo de recurso.

## Observações sobre o exemplo S3

- O CloudFormation gera o nome do bucket porque o template não define
  `BucketName`; isso reduz a chance de conflito com nomes globais já utilizados.
- A configuração de criptografia é SSE-S3 (`AES256`).
- O versionamento preserva versões anteriores dos objetos, o que também exige
  cuidado ao esvaziar o bucket para removê-lo.
- O bloqueio de acesso público é habilitado e a política nega tráfego sem HTTPS.
- Não há configuração de hospedagem de site público nem concessão de leitura
  pública.

## O que aconteceu na minha execução?

- **O que funcionou como esperado?**
- **Que erro ou dificuldade encontrei?**
- **Como investiguei ou resolvi?**
- **O que faria diferente numa próxima implantação?**
- **Que evidência não sensível posso registrar?** (por exemplo, captura de tela
  sem dados da conta ou identificadores privados)

## Próximos passos

- Comparar a criação manual de um recurso com a criação por stack.
- Observar como uma alteração no template afeta a stack numa atualização.
- Estudar parâmetros e tags para tornar templates reutilizáveis.
- Explorar regras de retenção e exclusão com cuidado para evitar perda de dados.
