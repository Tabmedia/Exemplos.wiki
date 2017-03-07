#Registrar log html#

`logMessage(message);`


#Trocar de página
**index começa a partir do 0**

`changePage(index)`

#Trocar de produto no modo grade
**index começa a partir do 1**

`goToProductAtIndex(index)`

#Abrir lâmina no modo grade

`openLeaf(idlâmina)`

#Abrir arquivo no modo grade

`openAttachment(idarquivo)`

#Abrir catálogo de produtos

`Tabmedia.openCatalog(null, null)`

#Abrir catálogo com produto selecionado e com um filtro específico selecionado (VA, Lâminas ou Arquivos)

*VA = va
*Lâminas = leaf
*Arquivos = file

`Tabmedia.openCatalog(”idproduto”, “va”)`

#Abrir grade
`Tabmedia.openGrid()`

#Iniciar uma apresentação no modo grade

`Tabmedia.openSpeciality(”especialidade”, visitação)`


#Iniciar uma apresentação a partir dos códigos dos produtos (mais utilizada pelos sistemas de visitação)

Exemplo: 
Função Javascript: Tabmedia.openProducts(”12;26;1235;2”)
	•	Os códigos dos produtos devem ser passados  separados por ;” 


Abrir menu de apresentações customizadas
Exemplo: 
Função Javascript: Tabmedia.openCustom()

Para adicionar dados de um doutor
Chame essa função antes de abrir um módulo

Função Javascript: Tabmedia.setDoctor(“12345”, “SP”, “Nome do Doutor”)

Exemplo: 
Tabmedia.setDoctor(“12345”, “SP”, “Nome do Doutor”)
Tabmedia.openCustom()

Recuperar JSON com informações de doutor, território e dados fornecidos pelo sistema de visitação

Função Javascript: getJSON()

	•	você de deverá implementar a função getPresentationJson(json) pois ela será chamada pelo aplicativo 

Retorno:
`{`
`"crm" : "123456", "crmUf" : "SP", "doctorId" : 98862,`
`"name" : “Nome do doutor", "tabmedia" :`
`{`
`"lineId" : 35,`
`"name" : "Representante 1103", "type" : "T",`
`"username" : "tab.1103"`
`}`
`}`
