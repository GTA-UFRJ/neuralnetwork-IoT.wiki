# Instalação da ferramenta

Este guia descreve a instalação da ferramenta DL-SAFE para um computador com sistema operacional Ubuntu 22.04. Todos os comandos devem ser executados como root; para executar comandos como root, execute o comando abaixo e insira a senha solicitada:

`sudo su`

Primeiramente instale os programas necessários para a execução da ferramenta:

`apt update`

`apt upgrade`

`apt install python3-pip git flex bison argus-server libpcap-dev -y`

`pip3 install watchdog torch pandas scikit-learn numpy ray[tune] pyarrow fsspec`

A seguir, baixe o código disponível no Github e adicione as permissões necessárias para a execução da ferramenta:

`cd ~`

`git clone https://github.com/GTA-UFRJ/neuralnetwork-IoT`

`cd neuralnetwork-IoT/`

`chmod +x processing.sh`

Instale da versão mais recente do cliente do Open Argus:

`wget https://github.com/openargus/clients/archive/refs/tags/v3.0.8.4.zip`

`unzip v3.0.8.4.zip`

`cd clients-3.0.8.4`

`./configure`

`make install`

`cd ..`

`rm v3.0.8.4.zip`

`rm -r clients-3.0.8.4`

Instale da versão mais recente do servidor do Open Argus:

`wget https://github.com/openargus/argus/archive/refs/heads/master-dev.zip`

`unzip master-dev.zip`

`cd argus-master-dev`

`./configure`

`make install`

`cd ..`

`rm master-dev.zip`

`rm -r argus-master-dev`

Por fim, baixe os conjuntos de dados já processados utilizados para o treinamento dos modelos:

`cd dataset`

`wget https://gta.ufrj.br/~chagas/UNSW_2018_IoT_Botnet_Full5pc_Train.csv`

`wget https://gta.ufrj.br/~chagas/UNSW_2018_IoT_Botnet_Full5pc_Test.csv`

`cd ..`

Opcionalmente, os conjuntos abaixo estão disponíveis para testar o treinamento de modelos em ambientes com recursos de hardware limitados:

`cd dataset`

`wget https://gta.ufrj.br/~chagas/UNSW_2018_IoT_Botnet_Full5pc_Train_Small.csv`

`wget https://gta.ufrj.br/~chagas/UNSW_2018_IoT_Botnet_Full5pc_Test_Small.csv`

`cd ..`

# Configuração da ferramenta

O arquivo "config.txt" contém as configurações utilizadas durante a execução da ferramenta. As configurações padrões podem ser utilizadas para execução da ferramenta quando instalada de acordo com este guia; segue abaixo uma descrição detalhada de todas as variáveis que podem ser modificadas no arquivo de configurações:

### Configurações de treinamento

* dataset_folder: Diretório contendo os datasets de treino e teste. Valor padrão: /root/neuralnetwork-IoT/dataset/

* train_dataset_name: Arquivo utilizado como dataset durante o treinamento dos modelos. Valor padrão: UNSW_2018_IoT_Botnet_Full5pc_Train.csv

* test_dataset_name: Arquivo utilizado como dataset durante o teste dos modelos. Valor padrão: UNSW_2018_IoT_Botnet_Full5pc_Test.csv

* lr: Valores de taxa de aprendizado utilizados durante a otimização por busca em grade. As taxas devem estar listadas entre colchetes e separadas por vírgulas, sem espaços entre cada taxa. Valor padrão: [1e-3,5e-4,1e-4]

* batch_size: Valores de tamanho de lote utilizados durante a otimização por busca em grade. Os tamanhos devem estar listados entre colchetes e separados por vírgulas, sem espaços entre cada tamanho. Valor padrão: [32,64,100,128,1000]

* epochs: Valores de número de épocas utilizados durante a otimização por busca em grade. Os números devem estar listados entre colchetes e separados por vírgulas, sem espaços entre cada número. Valor padrão: [5,10,100]

* architecture: Arquiteturas de redes neurais avaliadas durante a otimização por busca em grade. As arquiteturas devem estar listadas entre colchetes e separadas por vírgulas, sem espaço entre cada arquitetura. As arquiteturas disponíveis são: MLP1, MLP2, RNN1, RNN2, RNND, LSTM1, LSTMD e BLSTM1. Valor padrão: [MLP1,MLP2,RNN1,RNN2,RNND,LSTM1,LSTMD,BLSTM1]

* num_cpu: Número de núcleos de CPU utilizados durante o treinamento dos modelos. Valor padrão: 4

* num_gpu: Número de GPUs utilizadas durante o treinamento dos modelos. Este valor deve ser modificado somente caso deseje-se realizar o treinamento utilizando CUDA. Valor padrão: 0

### Configurações da ferramenta

* quantize: Variável booleana que determina se PTQ (Post-Training Quantization) será aplicada ao modelo selecionado durante a classificação. Valor padrão: False

* model_location: Diretório contendo os modelos de classificação. Valor padrão: /root/neuralnetwork-IoT/models/

* architecture: Arquitetura de rede neural selecionada para realizar a classificação. As arquiteturas disponíveis são: MLP1, MLP2, RNN1, RNN2, RNND, LSTM1, LSTMD e BLSTM1. Valor padrão: RNN1

# Execução da ferramenta

A ferramenta possui 2 modos de execução: treinamento e avaliação de modelos, e classificação em tempo real. Todos os comandos devem ser executados como root; para executar comandos como root, execute o comando abaixo e insira a senha solicitada:

`sudo su`

## Treinamento de modelo

Para realizar o treinamento de modelos de classificação, execute no diretório da ferramenta:

`python3 model_training.py > tuning_train_records.txt`

O treinamento gera um arquivo denominado "tuning_train_records.txt" no diretório da ferramenta: este arquivo contém os principais resultados obtidos durante o treinamento e validação dos modelos. Além deste arquivo, os resultados de teste para cada arquitetura avaliada durante o treinamento, assim como o respectivo modelo obtido durante o treinamento, estão disponíveis no diretório `~/ray_results`. Cada combinação de hiperparâmetros possui um diretório próprio; dentro de cada diretório, o modelo obtido está salvo como "model_tmp.pth", e os resultados de teste estão armazenados em "tuning_test_records.txt".

## Classificação em tempo real

Para executar a classificação em tempo real, execute no diretório da ferramenta:

`./processing.sh <janela_de_tempo>`

O comando recebe como argumento opcional a janela de tempo utilizada na classificação, em segundos. Caso nenhum argumento seja passado, a ferramenta utiliza a janela de tempo padrão de 5 segundos. Os resultados de classificação são salvos no arquivo "detection_results.txt".