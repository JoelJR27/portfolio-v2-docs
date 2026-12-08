# Regra de Negócio

- **RN01**: experiência tem ao menos 1 item na descrição.
- **RN02**: projeto tem ao menos 1 imagem e 1 tecnologia.
- **RN03**: não excluir tecnologia se algum projeto ficar sem nenhuma. Do jeito que deixei, ela precisa ser desvinculada de todos antes.
- **RN04**: a imagem usa external_url ou storage_key, conforme a origem.
- **RN05**: ao excluir um projeto, apagar também os registros em images e os arquivos na nuvem. A cascata remove só o vínculo.
