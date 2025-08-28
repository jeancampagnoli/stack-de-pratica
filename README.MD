# Estrutura do Projeto
/stack-de-pratica/
├── docker-compose.yml
├── .env
└── logstash/
    └── pipeline/
        └── logstash.conf


Este arquivo serve como a documentação perfeita para um projeto no GitHub ou para guardar em sua pasta local. Ele explica o que é a stack, por que ela é útil, e como qualquer pessoa pode configurá-la e usá-la do zero, incluindo as soluções para os problemas que encontramos.

Você pode copiar e colar o conteúdo abaixo diretamente em um arquivo chamado README.md.

Stack de Monitoramento e Logs com Zabbix e ELK (Docker)
Este projeto implementa uma stack de observabilidade completa utilizando Docker Compose. A solução integra o Zabbix para monitoramento de métricas e o Stack ELK (Elasticsearch, Logstash, Kibana) para gerenciamento centralizado de logs, fornecendo uma visão 360º da saúde e performance de uma infraestrutura.

📖 Índice
Sobre o Projeto

Arquitetura da Stack

Pré-requisitos

Como Iniciar

Acessando os Serviços

Guia de Uso Pós-Instalação

Solução de Problemas Comuns

Como Parar a Stack

🎯 Sobre o Projeto
Em ambientes modernos, não basta saber o que está acontecendo, mas também o porquê. Esta stack combina duas disciplinas essenciais da observabilidade:

Zabbix (Métricas): Funciona como o "médico" do sistema. Ele coleta dados numéricos (CPU, memória, latência) e status (serviço online/offline) para monitorar a saúde e a performance em tempo real. Ele responde à pergunta: "O que está acontecendo?".

ELK Stack (Logs): Funciona como o "detetive" do sistema. Ele coleta, processa e visualiza logs de texto para permitir a análise de causa raiz, depuração de erros e auditoria. Ele responde à pergunta: "Por que isso aconteceu?".

Juntos, eles permitem que você receba um alerta do Zabbix (ex: "Uso de CPU em 100%!") e investigue a causa no Kibana (ex: "Log de erro mostrando um loop infinito na aplicação X").

🏗️ Arquitetura da Stack
Todos os serviços são orquestrados via Docker Compose em uma rede isolada.

Zabbix:

zabbix-server: O serviço principal que coleta e processa as métricas.

zabbix-web: A interface web do Zabbix.

zabbix-agent: O agente que coleta dados da máquina hospedeira e dos contêineres.

postgres-db: Banco de dados PostgreSQL para armazenar os dados do Zabbix.

ELK Stack:

elasticsearch: Armazena e indexa os logs para buscas ultra-rápidas.

logstash: Recebe, processa e encaminha os logs para o Elasticsearch.

kibana: A interface web para visualizar, explorar e criar dashboards com os logs.

🛠️ Pré-requisitos
Para executar esta stack, você precisará de:

Docker

Docker Compose

🚀 Como Iniciar
Clone este repositório ou crie a estrutura de arquivos:
Certifique-se de que sua estrutura de pastas esteja exatamente assim:

/stack-observabilidade/
├── docker-compose.yml
├── .env
└── logstash/
    └── pipeline/
        └── logstash.conf
Crie o arquivo .env:
Este arquivo armazena as senhas do banco de dados.

Snippet de código

# Senhas para o banco de dados do Zabbix (PostgreSQL)
POSTGRES_USER=zabbix
POSTGRES_PASSWORD=zabbix_password
POSTGRES_DB=zabbix
Crie o arquivo de configuração do Logstash (logstash/pipeline/logstash.conf):
Este arquivo instrui o Logstash a ouvir na porta 5044 e enviar os dados para o Elasticsearch.

Snippet de código

input {
  tcp {
    port => 5044
    codec => json_lines
  }
}

output {
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
    index => "logstash-%{+YYYY.MM.dd}"
  }
}
Inicie a Stack:
Navegue até o diretório raiz (/stack-observabilidade/) e execute:

Bash

docker-compose up -d
Aguarde alguns minutos para que todas as imagens sejam baixadas e os serviços inicializados.

🌐 Acessando os Serviços
Serviço	URL de Acesso	Usuário Padrão	Senha Padrão
Zabbix	http://localhost:8080	
Kibana	http://localhost:5601	-	-
Logstash	localhost:5044 (TCP input)	-	-

Exportar para as Planilhas
🗺️ Guia de Uso Pós-Instalação
Monitore o Host e Contêineres no Zabbix:

Acesse a interface do Zabbix.

Vá em Configuration -> Hosts e clique em Zabbix server.

Na aba Templates, adicione os templates Linux by Zabbix agent e Docker by Zabbix agent.

Atenção: Para o monitoramento Docker funcionar, certifique-se de que a linha - /var/run/docker.sock:/var/run/docker.sock:ro está presente no volume do zabbix-agent no seu docker-compose.yml.

Envie Logs para o ELK:
Para testar o recebimento de logs, execute o seguinte comando no seu terminal:

Bash

echo '{"level": "info", "app": "meu-sistema", "message": "Teste de log inicial"}' | nc localhost 5044
Visualize os Logs no Kibana:

Acesse a interface do Kibana.

No menu, vá em Stack Management -> Data Views.

Clique em Create data view.

Use o padrão de índice logstash-* e siga os passos para salvar.

Após criar, acesse Discover no menu principal para ver seus logs.

⚙️ Solução de Problemas Comuns
Não consigo logar no Zabbix com Admin/zabbix:

Causa: O Zabbix Server ainda está inicializando o banco de dados.

Solução: Aguarde de 2 a 5 minutos após o docker-compose up e tente novamente. Verifique os logs com docker logs zabbix-server para ver o progresso.

"Connection refused" ao tentar enviar logs para a porta 5044:

Causa: O contêiner do Logstash não está rodando, geralmente por não encontrar o arquivo de configuração.

Solução: Verifique se o arquivo logstash/pipeline/logstash.conf existe e não está vazio. Verifique os logs com docker logs logstash para ver o erro exato.

Kibana não encontra o índice logstash-*:

Causa: Nenhum log chegou ao Elasticsearch ainda.

Solução: Envie um log de teste usando o comando nc (veja acima) e tente criar a Data View novamente.

🛑 Como Parar a Stack
Para parar todos os contêineres:

Bash

docker-compose down
Para parar e remover todos os dados (volumes), comece do zero:

Bash

docker-compose down -v
