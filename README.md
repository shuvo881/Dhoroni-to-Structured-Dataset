ssh -i machine_key.pem azureuser@20.198.17.163
docker build -t dataset-maker .
docker run -d --name dataset-container dataset-maker
docker rm dataset-container
docker logs dataset-container
docker start dataset-container
docker exec -it dataset-container bash

docker cp dataset-container:/app/Dhoroni_bangla_instruction_dataset.csv .
scp -i C:\Users\shuvo\Downloads\machine_key.pem azureuser@20.198.17.163:~/dataset_maker/Dhoroni_bangla_instruction_dataset.csv C:\Users\shuvo\Downloads\
