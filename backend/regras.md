# Regras de Negócio

## Entidades

### Projects

- **RN01**: projeto tem ao menos 1 imagem e 1 tecnologia.
- **RN02**: ao excluir um projeto, apagar também os registros em images e os arquivos na nuvem. A cascata remove só o vínculo.

### Experiences

- **RN01**: experiência tem ao menos 1 item na descrição.

### Technologies

- **RN01**: não excluir tecnologia se algum projeto ficar sem nenhuma. Do jeito que deixei, ela precisa ser desvinculada de todos antes.

- **RN04**: a imagem usa external_url ou storage_key, conforme a origem.
