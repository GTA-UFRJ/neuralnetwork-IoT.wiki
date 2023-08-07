# Instalação da ferramenta

Este guia descreve a instalação da ferramenta DL-SAFE para um computador com sistema operacional Ubuntu 22.04.

Primeiramente instale os programas necessários para a execução da ferramenta:

`sudo apt update`

`sudo apt install python3-pip git`

`pip3 install watchdog torch pandas scikit-learn numpy`

A seguir, baixe o código da ferramenta disponível no Github:

`git clone https://github.com/GTA-UFRJ/neuralnetwork-IoT`

E adicione as permissões necessárias para a execução da ferramenta:

`cd neuralnetwork-IoT/`

`sudo chmod +x processing.sh`

# Execução da ferramenta

A ferramenta possui 2 modos de execução: treinamento e avaliação de modelos, e classificação em tempo real. Todos os comandos devem ser executados como root; para executar comandos como root, basta executar o comando abaixo:

`sudo su`

## Treinamento de modelo

Para realizar o treinamento de modelos de classificação, execute no diretório da ferramenta:

`sudo python3 old_tool.py > tuning_train_records.txt`

O treinamento gera 3 arquivos no diretório da ferramenta: "model_tmp.pth", "tuning_train_records.txt" e "tuning_test_records.txt". "model_tmp.pth" é o melhor modelo obtido dada a grade de hiperparâmetros utilizada, "tuning_train_records.txt" são as métricas obtidas durante o treinamento dos modelos, e "tuning_test_records" são as métricas obtidas durante os testes dos modelos.

## Classificação em tempo real

Para executar a classificação em tempo real, execute no diretório da ferramenta:

`./processing.sh <janela_de_tempo>`

O comando recebe como argumento opcional a janela de tempo utilizada na classificação, em segundos. Caso nenhum argumento seja passado, a ferramenta utiliza a janela de tempo padrão de 5 segundos.