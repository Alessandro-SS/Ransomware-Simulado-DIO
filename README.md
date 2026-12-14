# Ransomware-Simulado-DIO

## 1. Objetivo do projeto

O objetivo deste projeto foi desenvolver uma demonstração educacional de como funciona a criptografia de arquivos em um cenário simulado de ransomware, utilizando Python e a biblioteca Fernet.

Todo o procedimento foi realizado em arquivos de teste, dentro de um ambiente controlado.

## 2. Estrutura do projeto

**Figura 1 — Organização dos arquivos no VS Code**

A primeira etapa foi criar a pasta do projeto `malware`, contendo:

- `ransomware.py`: script responsável pela simulação da criptografia.
- `descriptografar.py`: script utilizado para demonstrar a recuperação dos arquivos.
- `chave.key`: arquivo utilizado para armazenar a chave criptográfica.
- `LEIA ISSO.txt`: arquivo de aviso fictício da simulação.
- `teste_files/`: pasta com os arquivos utilizados nos testes.

## 3. Preparação dos arquivos de teste

**Figura 2 — Pasta teste_files**

Foram criados arquivos fictícios para verificar o comportamento da criptografia.

Essa etapa permitiu observar a diferença entre o conteúdo original e o conteúdo após a simulação.

## 4. Desenvolvimento do ransomware simulado

**Figura 3 — Código ransomware.py**

Foi desenvolvido um script em Python utilizando a biblioteca Fernet, responsável pela demonstração da criptografia.

O código realiza, em linhas gerais, as seguintes tarefas:

- Gera uma chave criptográfica.
- Armazena a chave no arquivo `chave.key`.
- Localiza os arquivos de teste.
- Realiza a criptografia dos arquivos selecionados.
- Cria um aviso fictício para representar uma situação simulada de ransomware.

## 5. Execução da simulação

**Figura 4 — Execução no terminal**

Após finalizar o script, foi realizada a execução pelo terminal do VS Code.

O terminal apresentou a mensagem:

`Ransomware executado com sucesso!`

Esse resultado indicou que a etapa de simulação foi concluída.

## 6. Verificação dos arquivos criptografados

**Figura 5 — Arquivos após a simulação**

Após a execução, foi realizada uma conferência dos arquivos da pasta de testes.

O conteúdo original deixou de estar diretamente legível, demonstrando o efeito da criptografia.

## 7. Desenvolvimento do script de descriptografia

**Figura 6 — Código descriptografar.py**

Foi criado um segundo script para demonstrar a recuperação dos arquivos.

Esse script utiliza a chave armazenada em `chave.key` para reverter a criptografia aplicada durante o teste.

## 8. Recuperação dos arquivos

**Figura 7 — Execução da descriptografia**

O script foi executado pelo terminal do VS Code.

A mensagem apresentada foi:

`Arquivos descriptografados com sucesso!`

Em seguida, foi verificado se os arquivos voltaram a apresentar seu conteúdo original.

## 9. Aviso fictício da simulação

**Figura 8 — Arquivo LEIA ISSO.txt**

Durante a demonstração, foi criado um aviso fictício para representar a comunicação normalmente associada a um cenário de ransomware.

Esse arquivo teve finalidade exclusivamente didática.

## 10. Aprendizados

Com a realização deste projeto, foi possível compreender:

- O funcionamento básico da criptografia de arquivos.
- A utilização da biblioteca Fernet em Python.
- A importância do armazenamento seguro das chaves criptográficas.
- A diferença entre criptografar e descriptografar arquivos.
- A importância de manter cópias de segurança.

## 11. Observação técnica importante

Foi identificado que o script de simulação gera uma nova chave durante sua execução. Se uma nova chave substituir a anterior, os arquivos criptografados anteriormente poderão não ser recuperados com a chave nova.

Por isso, a chave original deve ser preservada durante os testes. O arquivo `chave.key` também não deve ser publicado em repositórios públicos.

## 12. Medidas de prevenção

Algumas medidas importantes contra ransomware são:

- Manter backups atualizados e separados do ambiente principal.
- Manter o sistema operacional e os programas atualizados.
- Utilizar ferramentas de proteção confiáveis.
- Evitar executar arquivos de origem desconhecida.
- Utilizar contas com permissões limitadas.
- Monitorar alterações inesperadas em arquivos.

## 13. Conclusão

O projeto permitiu compreender, de maneira prática e controlada, como a criptografia pode afetar arquivos e como a utilização de uma chave adequada possibilita sua recuperação.

A atividade também reforçou a importância de boas práticas de segurança da informação, especialmente a proteção das chaves criptográficas e a realização de backups.

**Projeto concluído: Ransomware Simulado.**
