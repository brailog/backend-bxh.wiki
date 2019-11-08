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

## V1 
o problema dessa versão é que pode entrar no loop infinito não encontrando nenhum ID valido, isso por que
se existir 20 elementos no banco, mas todos estão indo de 15 até 35. Se você perceber, o rand vai procurar valores entre 1 e 20, ou seja, apenas 5 desses valores aleatórios podem ser validos.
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
## Versão Atual
Na versão atual, esse problema é reduzido, procurando sempre pelo ID inicial e o ID final, melhorando as
chances do "_algoritmos_" encontrar um ID aleatório.

```ruby
def getRandomId
    # Método recursivo para retornar um ID valido para usar como teste.
    json = self.class.get("/companies",@options2)
    randId = rand json.first["id"]..json.last["id"]
    checkid = getCompany(randId)
    if checkid.code == 404 # Se o CODE retornar 404 isso quer dizer que não encontrou um ID entre os aleatorios
        getRandomId        # Então de forma recursiva a função procurar um novo
    else
        randId
    end
end
```





***

Enfrentei um problema no _models_, quando fui fazer um _JOIN_ (uma relação entre Company e Project) para listar os projetos de uma determinada empresa eu tive um problema, o rails não conseguia identificar a relação entre as duas entidades. Pelo que pesquisei tudo estava no models em relação a dependendo de **_has_many, belongs_to[...]_**
A relação só funcionou depois de adicionar de forma explicita o nome da classe a chave estrangeira

**Localidade: **[app/models/project.rb](https://github.com/brailog/backend-bxh/blob/testquery/app/models/project.rb)

Ex. Não funcionou

```ruby
class Project < ApplicationRecord
  belongs_to :company
end
```
Ex. Funcinou 

```ruby
class Project < ApplicationRecord
  belongs_to :company, class_name: 'Company', foreign_key: 'company_id'
end
```

***
**Localidade:** [app/controllers/projects_controller.rb](https://github.com/brailog/backend-bxh/blob/testquery/app/controllers/projects_controller.rb)
Bom, da serie programação orientada a gambiarra acredito que para fazer a query que retorna o JSON (Projetos por empresas) não está implementando da melhor forma

```ruby
  def index
    if !params[:company_id].nil?
      @projectsbycompanyid = Project.joins(:company).where(projects: { company_id: params[:company_id] })
      render json: @projectsbycompanyid
    else
      @projects = Project.all
      render json: @projects
    end
  end
```

***
## Problema ainda não resolvido [RESOLVIDO]; 

eu simplesmente não sei o porque o company está sendo considerado vazio, esse trecho de codigo foi uma tentativa desesperada e inútil de fazer funcionar, mesmo passando de forma explicita um valor e mesmo passando um objeto da empresa ele não aceita

```ruby
require 'rails_helper'

RSpec.describe Project, :type => :model do    
  it "is valid with all valid attributes" do
    @name = Faker::Game.title
    @description = Faker::Game.genre
    @link1 = "www."+Faker::DcComics.hero+".com"
    @link2 = "www."+Faker::DcComics.villain+".com"
    @category = Faker::Music.genre
    json = HTTParty.get('http://localhost:3000/companies', :body => {})
    @company_id = json.first["id"]
    project = Project.new(
        {
                "name":@name,
                "description":@description,
                "link1":@link1,
                "link2":@link2,
                "category":@category,
                "company_id":@company_id
        }
)
    expect(project).to be_valid
  end
end
```
## Resolução 
Ainda não acho satisfatório mas está melhor que o anterior e o primordial, está rodando! 
Organizei as pastas no spec e comecei a usar _factorygirl_ e separei todos os .define no arquivo **factories**
acredito que é preciso passar um objeto ou algo do gênero para a variável da chave estrangeira, segue o script;

```ruby
require 'faker'

company = Company.new(
    {
    "name":"Heller LLC",
    "description":"Synergistic next generation matrices",
    "cnpj":"31171156000754",
    "phone":"(346) 103-3387 x790",
    "email":"nathan@mcdermott.net",
    "password":"12345678"
    }
)

company.save!

FactoryGirl.define do
    factory :project do
        name { Faker::Game.title }
        description { Faker::Movies::VForVendetta.speech }
        link1 { "www."+Faker::DcComics.hero+".com" }
        link2 { "www."+Faker::DcComics.villain+".com" }
        category { Faker::Music.genre }
        company_id { company.id }
    end 
end
```

* * *