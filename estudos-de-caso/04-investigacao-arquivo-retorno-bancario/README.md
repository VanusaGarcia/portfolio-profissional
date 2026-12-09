# Estudo de Caso 04 — Investigação de arquivo de retorno bancário não identificado pelo ERP

## 1. Contexto

Durante um atendimento de suporte ERP, foi identificado que um arquivo de retorno bancário de uma nova conta, vinculada a uma filial, estava disponível na pasta correta, mas não era apresentado pelo sistema na lista de arquivos para processamento.

A conta havia sido cadastrada recentemente e ainda não tinha histórico de utilização no processo.

## 2. Objetivo

Identificar por que o sistema não reconhecia o arquivo de retorno bancário, verificando se o problema estava relacionado ao próprio arquivo ou à configuração da conta bancária.

## 3. Minha atuação

- Verifiquei a localização do arquivo e comparei seu nome com os demais arquivos disponíveis.
- Realizei uma primeira tentativa de correção por meio do ajuste do nome do arquivo, mas o problema permaneceu.
- Utilizei análise assistida por inteligência artificial para comparar o arquivo não identificado com outros arquivos já processados e investigar possíveis diferenças.
- A análise apontou que o arquivo correspondia a uma conta bancária diferente das demais utilizadas na comparação.
- Confirmei com a cliente que se tratava de uma conta nova e que os demais dados da operação estavam corretos.
- Comparei o cadastro bancário da nova conta da filial com o cadastro de outra conta do mesmo banco que funcionava normalmente.
- Identifiquei uma diferença no preenchimento do número da conta: o cadastro funcional utilizava nove dígitos, completados com zeros à esquerda.
- Ajustei o cadastro da nova conta seguindo o mesmo padrão e verifiquei que o arquivo passou a ser listado pelo sistema.
- Realizei um teste adicional com um boleto da nova conta, utilizando um aplicativo bancário, para verificar se o código era reconhecido corretamente.

## 4. Resultado

Após o ajuste no cadastro bancário, o arquivo de retorno passou a aparecer na lista do sistema, permitindo seu processamento.

O teste adicional também confirmou que o boleto estava sendo reconhecido pelo aplicativo bancário.

A particularidade identificada foi registrada na documentação interna de procedimentos bancários, para apoiar futuras configurações e atendimentos.

## 5. Competências demonstradas

- Suporte funcional a sistemas ERP.
- Investigação e análise de problemas.
- Comparação de arquivos e cadastros.
- Análise de configurações bancárias.
- Utilização de inteligência artificial como ferramenta de apoio à investigação.
- Testes e validação funcional.
- Documentação e registro de conhecimento.

## 6. Observação

Este estudo de caso apresenta uma experiência prática de investigação de uma inconsistência na configuração bancária de um ERP. A inteligência artificial foi utilizada como apoio à comparação dos arquivos, enquanto a análise dos cadastros, a identificação da diferença, o ajuste e os testes foram realizados durante o atendimento.

As informações foram generalizadas para preservar a confidencialidade do cliente e dos sistemas envolvidos.
