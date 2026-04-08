# teste_atividade-debug-java-Grupo-Lucas
test001: Jogador vence (pedra ganha de tesoura)
Entrada: jogador: pedra 
computador: tesoura
Retorno esperado:
Computador escolheu: tesoura
Você venceu!
Resultado:
Computador escolheu: tesoura
Você venceu!

test002: Jogador perde (pedra perde para papel)
Entrada: jogador: pedra 
computador: papel
Retorno esperado:
Computador escolheu: papel
Você perdeu!
Resultado:
Computador escolheu: papel
Você perdeu!

test003: Empate
Entrada: jogador: papel 
computador: papel
Retorno esperado:
Computador escolheu: papel
Empate!
Resultado:
Computador escolheu: papel
Empate!

test004: Jogada inválida
Entrada: jogador: "banana"
Retorno esperado:
Jogada inválida!
Fim do programa
Resultado:
Jogada inválida!
Fim do programa

test005: Tesoura vence papel
Entrada: jogador: tesoura 
computador: papel
Retorno esperado:
Computador escolheu: papel
Você venceu!
Resultado:
Computador escolheu: papel
Você venceu!

Esse programa é um jogo de Pedra, Papel e Tesoura feito em Java. A pessoa digita a escolha dela e o computador escolhe uma opção aleatória.
Na versão corrigida, eu adicionei uma verificação pra ver se o jogador digitou certo. Se a pessoa escrever algo diferente de “pedra”, “papel” ou “tesoura”, o programa avisa que tá errado e encerra, evitando dar problema.
Depois disso, o programa compara a escolha do jogador com a do computador e mostra se ganhou, perdeu ou empatou. No final, ele também mostra que o programa acabou.
Essa correção deixou o código mais seguro e funcionando direitinho, sem dar erro com entrada inválida.
