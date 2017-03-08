##Requisitos:  
* Google Chrome Android
* Tabmedia v3.6.0+
<br/>

##Link base utlilizado

`intent://#Intent;scheme=tabmedia;package=br.com.tabmedia;B.launchedFromChrome=true;end`

```html
<a href="intent://#Intent;scheme=tabmedia;package=br.com.tabmedia;B.launchedFromChrome=true;end">Abrir Tabmedia</a>
```
<br/>
##Parâmetro:

Os parâmetros são passados após o package, ou seja, seguindo o exemplo anterior o item “launchedFromChrome” é um parametro com valor true.

Os tipos dos parâmetros são definidos por uma letra antes do nome do mesmo, no caso o launchedFromChrome é do tipo B que é boolean. 

##Tipos de parâmetros:

* String => S
* Boolean => B
* Byte => b
* Character => c
* Double => d
* Float => f
* Integer => i
* Long => l
* Short => s
<br/><br/>

#Apresentações

<br/>

##Iniciar uma apresentação no modo grade
* A especialidade deve ser passada no parâmetro specialityName do tipo String


`intent://#Intent;scheme=tabmedia;package=br.com.tabmedia;B.launchedFromChrome=true;S.specialityName=CLG;end`
<br/><br/>
	

##Iniciar uma apresentação no modo grade fornecendo os dados de um doutor (mais utilizada pelos sistemas de visitação) 

* A especialidade deve ser passada no parâmetro specialityName do tipo String
* Crm deve ser passado no parâmetro crm do tipo String
* Crm uf deve ser passado no parâmetro crmUF do tipo String
* O nome do doutor deve ser no parâmetro name do tipo String


`intent://#Intent;scheme=tabmedia;package=br.com.tabmedia;B.launchedFromChrome=true;S.specialityName=CLG;S.crm=12345;S.crmUF=SP;S.name=Doutor;end`
<br/><br/>


##Iniciar uma apresentação a partir dos códigos dos produtos (mais utilizada pelos sistemas de visitação)
* Os códigos dos produtos devem ser passados no parâmetro products separados por “,” , é do tipo String
	
`intent://#Intent;scheme=tabmedia;package=br.com.tabmedia;B.launchedFromChrome=true;S.products=12,1,567,34;end`

<br/><br/>
##Abrir uma apresentação a partir do id
* Funciona somente se o modo catálogo estiver habilitado
* O id da apresentação deve ser passado no extra  presentationId 


`intent://#Intent;scheme=tabmedia;package=br.com.tabmedia;B.launchedFromChrome=true;S.presentationId=123;end`

<br/><br/>

#Catálogo de produtos 

<br/>
##Abrir catálogo de produtos
`intent://#Intent;scheme=tabmedia;package=br.com.tabmedia;B.launchedFromChrome=true;S.page=presentationsCatalog;end`


* o id do produto deve ser passado no parâmetro productId do tipo String
* O menu deverá ser passado no parâmetro menu do tipo String : VA = "va", Lâminas = "leaf", Arquivos = "file"

intent://#Intent;scheme=tabmedia;package=br.com.tabmedia;B.launchedFromChrome=true;S.page=presentationsCatalog;S.menu=va;S.productId=123;end
<br/><br/>


#Abrir menu de apresentações customizadas

`intent://#Intent;scheme=tabmedia;package=br.com.tabmedia;B.launchedFromChrome=true;S.page=presentationsCustom;end`
<br/><br/>

#Treinamentos

<br/>
##Abrir módulo de treinamento

`intent://#Intent;scheme=tabmedia;package=br.com.tabmedia;B.launchedFromChrome=true;S.page=trainingCatalog;end`
<br/><br/>

##Selecionar um produto com um menu selecionado (Conteúdos ou Arquivos)
* O id do produto deve ser passado no parâmetro productId do tipo String
* O menu deve ser passado no parâmetro menu do tipo String (Conteúdos = content, Arquivos = file)

 
`intent://#Intent;scheme=tabmedia;package=br.com.tabmedia;B.launchedFromChrome=true;S.page=trainingCatalog;S.menu=content;S.productId=123;end`

<br/><br/>
##Abrir um treinamento a partir do id
* O id do treinamento deve ser passado no parâmetro presentationId do tipo String
 
	`intent://#Intent;scheme=tabmedia;package=br.com.tabmedia;B.launchedFromChrome=true;S.presentationId=123;end`


<br/><br/>

#Avaliações / Pesquisas

<br/>
##Abrir uma avaliação / pesquisa a partir do id
* O id da avaliação ou pesquisa deve ser passada no parâmetro evaluationId do tipo String

`intent://#Intent;scheme=tabmedia;package=br.com.tabmedia;B.launchedFromChrome=true;S.evaluationId=123;end`
<br/><br/>