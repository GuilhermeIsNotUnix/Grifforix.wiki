<p align="center">
  <img src="https://github.com/GuilhermeIsNotUnix/Grifforix/blob/main/assets/grifforix.png" width=40% heigth=40% alt="The grifforix, Marcos Paulo Soares">
</p>

<p align="center">O grifforix, Marcos Paulo Soares</p>

<br>

1. [O que é *grifforix*?](https://github.com/GuilhermeIsNotUnix/Grifforix/wiki/Home-pt%E2%80%90BR#o-que-%C3%A9-grifforix)  
1.1. [História do *grifforix*?](https://github.com/GuilhermeIsNotUnix/Grifforix/wiki/Home-pt%E2%80%90BR#hist%C3%B3ria-do-grifforix)
2. [Para que serve *grifforix*?](https://github.com/GuilhermeIsNotUnix/Grifforix/wiki/Home-pt%E2%80%90BR#para-que-serve-grifforix)
3. [Qual problema o *grifforix* resolve?](https://github.com/GuilhermeIsNotUnix/Grifforix/wiki/Home-pt%E2%80%90BR#qual-problema-o-grifforix-resolve)

# O que é *grifforix*?

*grifforix* (com 'g' minúsculo) é atualmente um algoritmo __experimental__ para gerar senhas aleatórias seguras usando métodos *CSPRNG*. Ele usa a classe *java.security.SecureRandom* do Java. Há planos para torná-lo também um software autenticador seguro no futuro.

### História do *grifforix*

O *grifforix* nasceu de uma ideia iniciada em 2023 de que a maioria das pessoas não utilizam senhas seguras e, além disso, da premissa de que não existem muitos softwares autenticadores gratuitos por aí, o *grifforix* surgiu como uma ideia de projeto para geração de senhas seguras e pretende também se tornar um autenticador seguro no futuro, tornando-se assim um gerenciador de senhas completo. Muito trabalho de pensamento foi feito e também muito estudo das técnicas de algoritmos RNGs. E atualmente, *grifforix* está na fase de um gerador de senhas seguras funcional-experimental com métodos *CSPRNG* (Gerador de números pseudo-aleatório criptograficamente seguros).

# Para que serve *grifforix*?

*grifforix* foi construído para fazer, em resumo, o seguinte:
* Gerar uma senha aleatória que seja segura e tenha uma boa combinação de todos os tipos de caracteres (letras minúsculas, letras maiúsculas, números e símbolos).

# Qual problema o *grifforix* resolve?

As aplicações do cotidiano recebem milhares de ataques todos os dias, muitas vezes devido a criptografia fraca ou senhas fracas criadas pelos usuários. Isso leva a desastres de segurança sérios e caros, muitas vezes resultando em vazamentos massivos de bancos de dados de aplicativos.

Por exemplo, imagine uma aplicação que salva senhas de usuários com uma criptografia fraca no banco de dados, se um invasor obtiver acesso ao banco de dados, ele poderá ler todas as senhas com pouco esforço. E muitos usuários usam a mesma senha em vários serviços pessoais, como e-mail, bancos, redes sociais. Isso cria uma catástrofe. E o que pode acontecer é uma realidade ainda pior se você não construir um sistema inteiro pensando na segurança do usuário...

*grifforix* oferece uma maneira de evitar ataques de força bruta em senhas ou vazamentos de senhas de bancos de dados, oferecendo uma maneira de ter senhas seguras e aleatórias, que você pode usar em aplicações com maior tranquilidade, pois é praticamente impossível quebrá-las ou predizê-las por um algoritmo de força bruta e incentivando o bom senso do usuário a usar senhas diferentes para aplicações diferentes.

Saiba mais sobre Como funciona e Como usar.