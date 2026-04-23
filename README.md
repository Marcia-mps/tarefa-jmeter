# Teste de Performance com Apache JMeter

## Descrição
Este projeto tem como objetivo realizar testes de performance em uma aplicação web utilizando o Apache JMeter. Foram simulados múltiplos usuários realizando requisições HTTP, com o intuito de avaliar o comportamento da aplicação sob carga.

## Objetivos do teste
- Avaliar o tempo de resposta da aplicação
- Identificar possíveis falhas durante múltiplas requisições
- Analisar a taxa de erro
- Medir o throughput (requisições por segundo/minuto)

## 🛠️ Ferramentas utilizadas
- Apache JMeter 5.6.3
- Java JDK 11 (Eclipse Temurin)
- CSV Data Set Config (parametrização de dados)

## Configuração do teste

### Thread Group
- Número de usuários: 20
- Ramp-up: 60 segundos
- Duração do teste: 180 segundos

### HTTP Request
- Método: GET
- Endpoint: `/`
- Servidor: www.youtube.com

### CSV Data Set
- Arquivo: `dados.csv`
- Variável utilizada: `palavra`
- Objetivo: simular dados dinâmicos nas requisições

## Resultados obtidos

Durante a execução dos testes, foram coletadas as seguintes métricas:

- Tempo médio de resposta
- Tempo mínimo e máximo
- Taxa de erro (%)
- Throughput (requisições por minuto)

Os resultados foram analisados através do Summary Report e detalhados no View Results Tree.

##  Observações
Durante o teste, foram identificadas algumas requisições com falha, indicando possíveis limitações ou comportamentos específicos do servidor sob carga.

##  Estrutura do projeto
- `teste-ebac.jmx` → Script de teste JMeter
- `dados.csv` → Massa de dados utilizada
- `Evidências JMeter.pdf` → Prints das configurações e resultados

## Evidências
As evidências da execução, incluindo configurações e resultados, estão documentadas no arquivo PDF disponível neste repositório.

## Próximos passos
- Implementar testes com diferentes cargas de usuários
- Testar outros endpoints da aplicação
- Automatizar análise de resultados
  
## Autora
Márcia Maria Paulino da Silva  
