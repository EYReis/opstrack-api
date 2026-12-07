!CI

OpsTrack API

A OpsTrack API é uma API desenvolvida em Python com Flask para acompanhamento de chamados (tickets) de suporte técnico. Ela disponibiliza informações sobre o status do serviço, chamados e usuários cadastrados.

Projeto desenvolvido para a disciplina de Integração e Entrega Contínua (ISW-032 — Fatec).

O projeto utiliza ferramentas de qualidade e automação:

Flask: desenvolvimento da API.
Flake8: análise estática e identificação de problemas no código.
pre-commit: execução automática de verificações antes dos commits.
pytest: testes automatizados.
pytest-cov: análise da cobertura dos testes.
Docker: containerização da aplicação.
GitHub Actions: integração contínua (CI).

Versão atual: 0.1.0

1. Pré-requisitos

Antes de começar, tenha instalado:

Python 3.12 ou superior.
Git.
Acesso à internet.
Docker (opcional), para executar a aplicação em container.

Para verificar as instalações:

bash
python --version
git --version
docker --version


No Windows, caso o comando python não funcione, utilize:

bash
py --version

2. Configurando o ambiente

Siga os passos na ordem apresentada. Todos os comandos devem ser executados no terminal.

Passo 1 — Clonar o repositório
bash
git clone https://github.com/EYReis/opstrack-api.git
cd opstrack-api

Passo 2 — Criar o ambiente virtual
bash
python -m venv venv


No Windows, caso necessário:

bash
py -m venv venv

Passo 3 — Ativar o ambiente virtual

Windows (PowerShell):

powershell
venv\Scripts\Activate.ps1


Windows (CMD):

cmd
venv\Scripts\activate


Mac/Linux:

bash
source venv/bin/activate


Após a ativação, o terminal deverá apresentar (venv).

Todos os próximos passos devem ser executados com o ambiente virtual ativo.

Caso o PowerShell bloqueie a execução de scripts:

powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned

Passo 4 — Instalar as dependências
bash
pip install -r requirements-dev.txt


Esse arquivo reúne as dependências da aplicação e as ferramentas utilizadas durante o desenvolvimento.

Passo 5 — Instalar os hooks do pre-commit
bash
pre-commit install


Esse comando ativa os hooks do Git para executar as verificações configuradas antes de cada commit.

A instalação deve ser realizada em cada novo clone do projeto.

Passo 6 — Executar as verificações
bash
pre-commit run --all-files


Em seguida:

bash
pytest


Resultado esperado dos testes:

text
7 passed
Required test coverage of 85% reached.

3. Executando a aplicação

Com o ambiente virtual ativo, execute na raiz do projeto:

bash
flask --app app run


A aplicação ficará disponível em:

text
http://127.0.0.1:5000

Endpoints disponíveis
Endpoint	Descrição
/	Informações gerais do serviço
/status	Verificação de disponibilidade
/version	Versão atual da API
/tickets	Lista de chamados cadastrados
/usuarios	Lista de usuários cadastrados
/sobre	Informações sobre o projeto
Exemplos de respostas

GET /

json
{
  "servico": "OpsTrack API",
  "status": "online"
}


GET /status

json
{
  "status": "ok"
}


GET /version

json
{
  "versao": "0.1.0"
}


GET /sobre

json
{
  "nome": "OpsTrack API",
  "versao": "0.1.0"
}


Para encerrar a aplicação, pressione Ctrl+C no terminal.

4. Testes automatizados

Os testes automatizados são implementados utilizando pytest e pytest-cov.

A estrutura dos testes é organizada da seguinte maneira:

text
opstrack-api/
│
├── app.py
├── pytest.ini
│
└── tests/
    ├── conftest.py
    └── test_api.py

Executando os testes
bash
pytest


O projeto utiliza o pytest.ini para configurar a execução dos testes e a medição da cobertura de código.

Cobertura mínima

A meta de cobertura estabelecida é de 85%.

O pytest está configurado para falhar caso a cobertura fique abaixo desse percentual.

Exemplo de resultado esperado:

text
Name     Stmts   Miss  Cover
----------------------------
app.py      22      1    95%
----------------------------
TOTAL       22      1    95%

Required test coverage of 85% reached.
7 passed

Testes implementados
Teste	Descrição
test_raiz_informa_servico_online	Verifica o status da API
test_status_retorna_ok	Verifica o endpoint de status
test_tickets_retorna_lista_com_id_e_titulo	Verifica a listagem de chamados
test_usuarios_retorna_dois_usuarios	Verifica a listagem de usuários
test_rota_inexistente_retorna_404	Verifica o tratamento de rotas inexistentes
test_version_retorna_versao	Verifica a versão da API
test_sobre_retorna_nome_e_versao	Verifica as informações do projeto

Toda nova rota implementada deve possuir testes correspondentes.

5. Qualidade de código

O projeto utiliza ferramentas de análise estática e padronização para manter a qualidade e a organização do código.

Flake8

O Flake8 identifica problemas relacionados à qualidade e ao estilo do código Python.

Para executar manualmente:

bash
flake8 .


A configuração fica no arquivo .flake8.

pre-commit

O pre-commit automatiza as verificações antes da criação de cada commit.

Para executar manualmente todos os hooks:

bash
pre-commit run --all-files


Para verificar a versão instalada:

bash
pre-commit --version


Para instalar os hooks:

bash
pre-commit install


O arquivo .pre-commit-config.yaml centraliza as ferramentas e regras utilizadas pelo projeto.

As verificações executadas dependem dos hooks configurados nesse arquivo.

Quando uma verificação falha, o commit é bloqueado até que os problemas sejam corrigidos.

Corrigindo problemas no commit
Verifique a mensagem de erro apresentada no terminal.
Abra o arquivo indicado.
Corrija o problema.
Salve as alterações.
Adicione novamente os arquivos ao staging.
bash
git add .

Execute novamente:
bash
git commit -m "fix: corrige problemas de qualidade"

6. Fluxo de contribuição

O desenvolvimento utiliza branches para organizar as alterações e evitar commits diretamente na branch main.

Passo 1 — Atualizar a main
bash
git checkout main
git pull origin main

Passo 2 — Criar uma branch

Exemplo para uma nova funcionalidade:

bash
git checkout -b feature/nome-da-tarefa

Passo 3 — Desenvolver e testar

Após implementar as alterações, execute:

bash
pytest


Também é recomendado executar:

bash
pre-commit run --all-files

Passo 4 — Criar um commit
bash
git add .
git commit -m "feat: adiciona nova funcionalidade"


Padrões recomendados para as mensagens:

Prefixo	Utilização
feat:	Nova funcionalidade
fix:	Correção de problemas
docs:	Alterações na documentação
test:	Criação ou atualização de testes
chore:	Manutenção e configurações
refactor:	Refatoração do código
Passo 5 — Enviar a branch
bash
git push -u origin feature/nome-da-tarefa

Passo 6 — Criar um Pull Request

No GitHub:

Acesse o repositório.
Abra um Pull Request da sua branch para main.
Solicite revisão das alterações.
Aguarde a aprovação das verificações da CI.
Realize o merge após a aprovação.
7. Versionamento (SemVer)

O projeto utiliza o padrão Semantic Versioning (SemVer) para identificar suas versões.

O formato adotado é:

text
MAJOR.MINOR.PATCH


Onde:

MAJOR: alterações incompatíveis com versões anteriores.
MINOR: novas funcionalidades compatíveis com versões anteriores.
PATCH: correções de erros compatíveis com versões anteriores.
Versão inicial

A primeira versão do projeto é:

text
v0.1.0


O número 0 na posição MAJOR indica que o projeto ainda está em desenvolvimento inicial.

Criando uma nova tag

Para criar uma tag de versão:

bash
git tag -a v0.1.0 -m "Primeira versão do projeto"


Para enviar a tag ao GitHub:

bash
git push origin v0.1.0


Para listar as versões:

bash
git tag


As tags permitem identificar os commits correspondentes a cada versão publicada.

8. Executando com Docker

O projeto possui um Dockerfile para empacotar a aplicação utilizando Python 3.12 e Gunicorn como servidor de aplicação.

O Docker permite executar a API sem precisar configurar manualmente um ambiente virtual na máquina.

Construindo a imagem

Na raiz do projeto, execute:

bash
docker build -t opstrack-api:0.1.0 .


O ponto final indica que o Docker deve utilizar a pasta atual como contexto de construção.

Executando o container
bash
docker run -d --name opstrack -p 8000:8000 opstrack-api:0.1.0


Parâmetros utilizados:

-d: executa o container em segundo plano.
--name opstrack: define o nome do container.
-p 8000:8000: mapeia a porta 8000 da máquina para a porta 8000 do container.
Acessando a API

A aplicação ficará disponível em:

text
http://localhost:8000


Para testar o status:

bash
curl http://localhost:8000/status


Resposta esperada:

json
{
  "status": "ok"
}

Verificando o container

Listar containers ativos:

bash
docker ps


Consultar logs:

bash
docker logs opstrack

Parando e removendo o container
bash
docker stop opstrack
docker rm opstrack


Para realizar as duas operações em um único comando:

bash
docker rm -f opstrack

Problemas comuns
Problema	Solução
port is already allocated	Utilize outra porta, como -p 8001:8000
name already in use	Remova o container anterior com docker rm -f opstrack
Container não inicia	Consulte os logs com docker logs opstrack
9. Integração Contínua (CI)

O projeto utiliza GitHub Actions para automatizar a execução de verificações durante o processo de desenvolvimento.

A pipeline está configurada em:

text
.github/workflows/ci.yml

Etapas da pipeline

A pipeline possui dois jobs principais:

Job 1 — Test

Configuração do ambiente Python.
Instalação das dependências.
Execução dos testes automatizados.
Verificação da cobertura de código.

Job 2 — Docker

Construção da imagem Docker.
Inicialização do container.
Verificação da disponibilidade da API através do endpoint /status.

O job Docker depende da aprovação do job Test.

Fluxo de integração contínua
text
Desenvolvimento
       |
       v
Pull Request
       |
       v
GitHub Actions
       |
       v
Execução dos testes
       |
       v
Construção da imagem Docker
       |
       v
Teste do container
       |
       v
Pipeline aprovada
       |
       v
Merge na main


A pipeline ajuda a identificar problemas antes que as alterações sejam integradas à branch principal.

O status da execução pode ser acompanhado pelo badge disponível no início deste README.

10. Estrutura do projeto

A organização geral do repositório é apresentada abaixo:

text
opstrack-api/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── tests/
│   ├── conftest.py
│   └── test_api.py
│
├── app.py
├── Dockerfile
├── .dockerignore
├── .flake8
├── .pre-commit-config.yaml
├── pytest.ini
├── requirements.txt
├── requirements-dev.txt
└── README.md

11. Boas práticas do projeto

Para manter a qualidade e a organização do código, recomenda-se:

Desenvolver novas funcionalidades em branches separadas.
Criar testes para todas as novas rotas.
Manter a cobertura de testes igual ou superior a 85%.
Executar o Flake8 antes de enviar alterações.
Manter o pre-commit instalado e ativo.
Não ignorar os hooks com --no-verify sem necessidade.
Não versionar o ambiente virtual venv.
Não armazenar senhas, tokens ou outras credenciais no repositório.
Atualizar a documentação sempre que novas funcionalidades forem implementadas.
Criar tags Git para identificar novas versões do projeto.
12. Considerações finais

A OpsTrack API foi desenvolvida com o objetivo de aplicar conceitos de desenvolvimento de APIs, testes automatizados, controle de versão, containerização e integração contínua.

O projeto demonstra a utilização de práticas de DevOps para melhorar a qualidade, a confiabilidade e a organização do processo de desenvolvimento de software.

Disciplina: Integração e Entrega Contínua (ISW-032)

Instituição: Fatec

Projeto: OpsTrack API

Versão: 0.1.0