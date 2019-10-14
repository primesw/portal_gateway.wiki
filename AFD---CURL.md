`curl -i --user email@seudominio.com.br:suasenha -H "Content-Type: application/json" -H "Accept: application/json" -X POST -d '{"nfr":"00000000009999999", "dataHoraInicio":"20190401", "dataHoraTermino":"20190410"}' https://portal.primesw.com.br/gateway/rest/afd`

`HTTP/2 200 `
`x-powered-by: Undertow/1`
`server: WildFly/10`
`content-type: application/json`
`date: Mon, 14 Oct 2019 18:25:32 GMT`
`via: 1.1 google`
`alt-svc: clear`

`{`
  `"success" : true,`
  `"message" : "Sucesso",`
  `"rows" : [ {`
    `"nsr" : 132,`
    `"pis" : "008079148722",`
    `"dataHora" : "20190408T130300"`
  `}, {`
    `"nsr" : 133,`
    `"pis" : "008079148722",`
    `"dataHora" : "20190408T142100"`
  `}, {
...`
