## Definição
 
Nesse documento está todo o planejamento, que envolve o processo de desenvolvimento de um produto de software.
 
Para constante melhoria do projeto, a execução do projeto foi feito seguindo o Ágil adaptado com o SAFe para aumentar a produtividade e eficiência do mesmo.
 
Seguiremos o SCRUM e XP para o desenvolvimento e gerenciamento do projeto.
 
A duração das sprints são de 1 mês.
 
O gerenciamento da sprint será feito por quadros kanban, na qual teremos 9 quadros principais, os kanbans se encontram nos Boards do github, utilizando como base o zenhub:

* **Epic**: Épicos do software.

* **Features**: Features do software.

* **New issues:** Novas histórias de usuário, _bug reports_ ou qualquer tipo de situações de trabalho relacionadas ao desenvolvimento da aplicação que ainda não foram mapeadas, pontuadas ou priorizadas e consequentemente alocadas nos demais quadros.

* **Ice Box:** Issues congeladas por dependência de outras, por alguma necessidade de reavaliação da necessidade ou do esforço necessário para concluí-la, por dependência de funcionalidades externas que não são disponibilizadas pelos mantenedores, por temporária incapacidade da equipe de solucionar determinado problema, etc.

* **Backlog:** _Board_ para histórias/tarefas ou correções já mapeadas e priorizadas. É importante esclarecer que nesse quadro, a prioridade é definida pela posição da _issue_ na board, sendo que as posições superiores determinam maior relevância para o projeto.

* **Sprint Backlog:** _Issues_ alocadas para os pares na sprint corrente ou _bug fixes_ de alta prioridade.

* **Review:** Tarefas concluídas que necessitam de revisão para entrarem no _Core_.

* **Done:** Código já revisado que pode ser anexado ao _Core_ na próxima release.

* **Closed:** _Issues_ fechadas já anexado ao _Core_.
 
## Níveis
 
Há uma adaptação em 3 principais níveis dentro do processo (portifólio, programa e time), o nível de portfólio é responsável por gerar boa parte da documentação do projeto aplicando as 3 atividades principais da engenharia de requisitos, que são elicitação, modelagem e análise, o nível de programa é onde irá documentar a arquitetura, as ferramentas de UX e definir o product backlog com sua rastreabilidade e o nível de time que é onde irá codificar a solução, está dividido em desenvolvimento que irá executar a sprint e gestão na qual irá aplicar as práticas do scrum.
 
## Papéis

* **Scrum Master**: Responsável por garantir que os valores scrum sejam adotados e praticados

* **Scrum Team**: Transforma o Product Backlog em incrementos de funcionalidades potencialmente entregáveis em cada Sprint utilizando de boas práticas definidas no XP.

* **Product Owner**: Responsável por gerenciar o product backlog e responsável pelo produto, são os stakeholders, ou seja, as pessoas interessadas no software.

* **Devops**: Responsável por toda a parte de infraestrutura e pipeline do projeto.

* **Architecture Owner**: Responsável por definir a estrutura, a organização e a forma de manutenção do software, atuando junto ao Agile Team em uma abordagem colaborativa e incremental.

## Artefatos
 
Temos como artefatos do projeto:
 
* Documento de arquitetura
* Documentos UX
* Product backlog e Sprints backlog
* Rastreabilidade
* Revisão e retrospectiva da sprint
* Planos de melhoria
* Incremento do produto
* Produto final
 
## Modelo BPMN
 
![processo_desenvolvimento](https://user-images.githubusercontent.com/14116020/27970956-40c3d058-6327-11e7-9a29-af4bfd75330a.png)