### Aqui vou relatando problema me demorei um certo tempo para resolver ou achei valido reportar.

**Localidade:** cucumber/features/hooks/company_hook.rb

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