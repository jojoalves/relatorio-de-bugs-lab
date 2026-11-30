# Atividade: Primeiro Teste de Software

**Estudante:** Jordana Barbosa Alves
**Curso e período:** Bacharelado em Sistemas de Informação, 8º período
**Disciplina:** Teste de Software

## Sistema testado
SauceDemo (https://www.saucedemo.com/)

## Classificação do teste realizado
- **Nível: sistema.** Usei a loja completa pelo navegador, do login à lista de produtos, sem isolar nenhuma parte dela.
- **Objetivo: funcional.** Cada caso confere uma função da loja, como entrar na conta, recusar senha errada e colocar um item no carrinho, e não velocidade ou aparência.
- **Visão do código: caixa-preta.** Não vi o código-fonte; os resultados esperados saíram do comportamento que a loja deveria ter.
- **Execução: dinâmico.** Os casos foram executados com a loja funcionando, e não apenas lidos ou revisados.
- **Modo: manual.** Segui cada passo pessoalmente e comparei a tela com o resultado esperado, sem script.
- **Motivo: teste novo.** Foi a primeira vez que esses casos rodaram; se forem repetidos depois de uma correção, passam a ser teste de regressão.

## Casos de teste
![CT-01](ct-01.png)
![CT-02](ct-02.png)
![CT-03](ct-03.png)
![CT-04](ct-04.png)

## Execução
![Execução do teste](execucao.png)

| Caso | Resultado | Evidência |
|---|---|---|
| CT-01: Login com credenciais válidas | Passed | [captura](evidencias/ct-01-evidencia.png) |
| CT-02: Login com senha incorreta | Passed | [captura](evidencias/ct-02-evidencia.png) |
| CT-03: Adicionar produto ao carrinho | Passed | [captura](evidencias/ct-03-evidencia.png) |
| CT-04: Imagens dos produtos com problem_user | Failed | [captura](evidencias/ct-04-evidencia.png) |

## Defeito encontrado
https://github.com/jojoalves/relatorio-de-bugs-lab/issues/1

## Indo além: usuário bloqueado
Antes de executar, escrevi o resultado esperado: o sistema não deve deixar o `locked_out_user` entrar e deve explicar o motivo.
- Passos: (1) digitar `locked_out_user` no campo Username; (2) digitar `secret_sauce` no campo Password; (3) clicar em Login.
- Resultado esperado: o usuário continua na tela de login e aparece uma mensagem dizendo que a conta está bloqueada.
- Resultado obtido: a tela de login continua aberta, com a mensagem "Epic sadface: Sorry, this user has been locked out."
- Veredito: Passed, porque o sistema reagiu como esperado. [captura](evidencias/ct-05-evidencia.png)

## Respostas às perguntas para refletir
1. Se eu olhar a tela primeiro, acabo usando o que vi como referência e aceito o erro como normal. Escrevendo antes, o esperado vem da regra da loja. No CT-04 isso fez diferença: eu já tinha escrito que cada produto mostraria a própria imagem, então seis fotos iguais de cachorro não tinham como passar.
2. O CT-04 é a instrução de verificação: diz como testar e o que deveria acontecer, e serve para qualquer execução futura. A issue é o registro de uma falha que aconteceu, com ambiente, passos, evidência, severidade e prioridade, feita para quem vai corrigir. Sem o caso, não se sabe como o problema foi achado nem como confirmar a correção; sem a issue, a falha fica só no Qase e ninguém a corrige. Os links entre os dois garantem a rastreabilidade.
3. Não. Foram só quatro casos, quase todos com o `standard_user`, e muita coisa ficou de fora: o checkout, a ordenação, a remoção de itens e os outros usuários de teste. Um teste só consegue mostrar que um defeito existe; ele não prova que não há outros.
4. Começaria pelo que dá prejuízo direto: finalizar uma compra inteira e conferir subtotal, imposto e total. Depois testaria os campos obrigatórios do checkout, o filtro de ordenação, a remoção de itens do carrinho e o comportamento de cada usuário de teste, como `problem_user` e `error_user`. Por fim, automatizaria os casos de login e carrinho para rodá-los a cada nova versão.
5. A resposta da pergunta 5 está na seção "Classificação do teste realizado".
6. Teste unitário verifica uma função isolada do código, e eu não tive acesso ao código: testei a loja inteira pela interface. Teste de carga mede o sistema com muitos usuários ao mesmo tempo, e aqui houve só uma pessoa executando um passo por vez, sem medir nada de desempenho.
