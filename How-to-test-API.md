Um "passo a passo" de como efetuar o testes  da API feitos até agora no backend. gem necessárias para a execução dos testes - _faker, httparty, cucumber e rspec_ -
O teste valida a requisição com o servidor e se os métodos _POST, GET, PUT, DELETE_ está funcionando de acordo com o esperado. 
[**backend-bxh/cucumber**](https://github.com/brailog/backend-bxh/tree/develop/cucumber) 

Chegando na pasta, apenas é preciso executar digitando _cucumber_ e esperar o teste ser executado. 

* * *

Para testar usando _RSPEC_ basta executar o seguinte comando na "_raiz_" do projeto;

**rspec spec/models/arquivo.rb**