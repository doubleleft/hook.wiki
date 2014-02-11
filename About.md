### What?
O objetivo do dl-api é eliminar a repetição de fazer back-end nos projetos. No geral, as tarefas são as mesmas, e perdemos muito tempo replicando elas a cada projeto. Nosso código fica descartável e sempre nos repetimos, fazendo a mesma feature todas as vezes. 

Para exemplificar, essas são especificações reais de back-end de projetos:
- http://docs.cheetos.apiary.io
- http://docs.clubsocial.apiary.io/
- http://docs.plugados.apiary.io/
- http://docs.bobs.apiary.io/

Tem algo similar nelas? :)

O que a gente tá fazendo não é novidade, esse modelo já existe e cada vez mais vai virar padrão. Alguns exemplos similares:
- http://parse.com
- https://www.meteor.com/
- http://hood.ie/

Nesse caso não estamos [re-inventando](http://www.joelonsoftware.com/articles/fog0000000007.html) a [roda](http://zehfernando.com/2013/in-defense-of-reinventing-the-wheel/), estamos encapsulando o core de todos os nossos projetos, em uma framework que realmente nos traga produtividade. Um projeto de login+signup+votação clássico, não precisa mais de dois devs. Não precisa de um framework gigante que faz ORM+rotas. Não tem confusão de especificação. E o mais importante: podemos instalar em qualquer lugar, para qualquer cliente.

### Contributing
Isso significa que o dl-api não é mágico. Ele é _apenas_ um framework interno. Que todos os devs devem contribuir e ajudar a evoluir. Ele é uma das inúmeras peças que vamos ter para evitar repetição, para aumentar inovação e ir mais cedo pra casa. Ou seja: se tem bug, se falta uma feature que você precisa, faça você mesmo. 

Você pode fazer isso de diversas formas:

1) Abrir um issue (uma sugestão de feature, report de bug) em um desses repos:
- Core/REST API - https://github.com/doubleleft/dl-api/issues
- JavaScript Client - https://github.com/doubleleft/dl-api-javascript/issues

2) Fazer um pull request

Você pode fazer um push direto no repositório, mas tem que ter muita certeza que não está quebrando nada. Pra isso, o melhor jeito de contribuir é fazer um pull-request. Você pode criar um branch, fazer um fork ou simplesmente abrir uma issue com o teu changeset.

3) Discutir para achar uma solução

Se está incerto sobre o que fazer, temos uma sala no Kato chamada dl-api. Vamos deixar essa sala dedicada para updates/status/discussões em torno do dl-api.

Qualquer contribuição é bem-vinda: bug reports, exemplos, documentação.

### Projects
O dl-api é um padrão a partir de agora. O seu próximo projeto certamente usará dl-api. Para não usarmos, precisamos ter uma razão muito clara e discutir bastante antes. Por que fazer algo from scratch se podemos criar um módulo? Ao invés de pensar "não existe isso no dl-api", podemos pensar "como seria implementar isso no dl-api e nunca mais escrever isso?". 

Vamos eliminar o gap entre front-end e back-end. Se você é front-end (HTML, iOS, Android, whatever), você certamente vai mexer em PHP para extender um módulo e implementar uma nova feature. Ou apenas melhorar o client JavaScript. Se você é back-end, você vai ajudar a criar diversos módulos, resolver bugs e gerar novas ferramentas a partir disso. 

Nesse estágio é importante abraçar a causa e fazer acontecer. Contribuir (inclusive com esse About). Não podemos mais perder tempo com o trivial. 