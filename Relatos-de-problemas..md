### Aqui vou relatando problema me demorei um certo tempo para resolver ou achei valido reportar.

**Localidade:** [cucumber/features/hooks/company_hook.rb](https://github.com/brailog/backend-bxh/blob/develop/cucumber/features/hooks/company_hook.rb)

Formato do JSON o formato é: - é preciso deixar explicito a tabela, por exemplo.
```ruby
@body = {
        company: {
            "name":@name,
            "description":@description,
            "cnpj":@cnpj,
            "phone":@phone
        }
}
```
e não:
```ruby
@body = {
        "name":@name,
        "description":@description,
        "cnpj":@cnpj,
        "phone":@phone
}
```

***

**Localidade:** [cucumber/features/pages/company_page.rb](https://github.com/brailog/backend-bxh/blob/develop/cucumber/features/pages/company_page.rb)

Para se manter as características de independência dos teste _(FIRST)_ é for preciso criar um método para dar um "get" em um ID aleatório, acredito que não implementei a forma mais efetiva para esse método 

```ruby
def getRandomId
    # Método recursivo para retornar um ID valido para usar como teste.
    len = self.class.get("/companies",@options2)
    randId = rand 1..len.length
    checkid = getCompany(randId)
    if checkid.code == 404 # Se o CODE retornar 404 isso quer dizer que não encontrou um ID entre os aleatorios
        getRandomId        # Então de forma recursiva a função procurar um novo
    else
        randId
    end
end
```

***

Created by: brailog