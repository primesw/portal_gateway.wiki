Exemplo:
![](https://github.com/primesw/portal_gateway/blob/master/request_soapui.png)

Requisição:

> {
> 	"employerDoc":"58.191.319/0001-21",
> 	"employeeIdType":"pis",
> 	"employeeId":"12901458698",
> 	"dataHoraInicio":"20190621",
> 	"dataHoraTermino":"20190622"
> }

Resposta:

> {
>    "success": false,
>    "message": "Success",
>    "employerName": "EMPRESA EM EXPANSAO LTDA",
>    "employeeName": "MARIA DOS SANTOS ALVES",
>    "cnpj": "58.191.319/0001-21",
>    "pis": "12901458698",
>    "leaf":    {
>       "itens":       [
>                   {
>             "data": "20190621",
>             "intervals":             [
>                               {
>                   "dateTime": "0538",
>                   "type": "Marcacao"
>                },
>                               {
>                   "dateTime": "1032",
>                   "type": "Marcacao"
>                },
>                               {
>                   "dateTime": "1132",
>                   "type": "Marcacao"
>                },
>                               {
>                   "dateTime": "1339",
>                   "type": "Marcacao"
>                }
>             ],
>             "chp": "0720",
>             "hw": "0701",
>             "hwr": "0701",
>             "hwn": "0000",
>             "hnw": "0019",
>             "hi": "0000",
>             "lack": false,
>             "extras": [],
>             "paidWeeklyBreak":             {
>                "value": 0,
>                "mode": "Unidade"
>             },
>             "hourBankBalance": "-0054",
>             "hourBankUsing": true,
>             "justsPartial": []
>          },
>                   {
>             "data": "20190622",
>             "intervals": [],
>             "chp": "0000",
>             "hw": "0000",
>             "hwr": "0000",
>             "hwn": "0000",
>             "hnw": "0000",
>             "hi": "0000",
>             "lack": false,
>             "extras": [],
>             "paidWeeklyBreak":             {
>                "value": 0,
>                "mode": "Unidade"
>             },
>             "hourBankBalance": "-0054",
>             "hourBankUsing": true,
>             "justsPartial": []
>          }
>       ],
>       "total":       {
>          "chp": "0720",
>          "ht": "0701",
>          "htr": "0701",
>          "htn": "0000",
>          "hnt": "0000",
>          "hi": "0000",
>          "faltas": 0,
>          "extras": [],
>          "paidWeeklyBreak":          {
>             "value": 0,
>             "mode": "Unidade"
>          },
>          "banco": "-0054",
>          "bancoAuto": false
>       }
>    }
> }