# AWS Cloud Foundations: Persistência de Dados e Recuperação com Amazon EBS

## 📖 Introdução
Em arquiteturas de nuvem, a resiliência dos dados é fundamental. Este projeto documenta minha experiência prática no gerenciamento do **Amazon EBS (Elastic Block Store)**. O objetivo foi garantir que os dados de uma aplicação não apenas persistissem após o encerramento de uma instância, mas que também pudessem ser recuperados rapidamente em caso de falha ou exclusão acidental.

Embora minha base principal não seja Linux, utilizei a **CLI (Interface de Linha de Comando)** para realizar toda a configuração do sistema de arquivos, demonstrando a importância de dominar ferramentas fundamentais para a administração de infraestrutura AWS.

---

## 🛠️ O Desafio Técnico
O projeto foi dividido em quatro fases críticas:
1. **Provisionamento e Elasticidade:** Criação e anexo de volumes sob demanda.
2. **Administração de Sistemas:** Preparação do disco via Linux CLI.
3. **Segurança e Backup:** Criação de Snapshots incrementais.
4. **Disaster Recovery:** Restauração completa de dados perdidos.

---

## 🚀 Guia Passo a Passo

### 1. Criando e Anexando o Volume
O processo iniciou com a criação de um volume de **1 GiB** do tipo **gp2**. Uma configuração vital aqui foi a Zona de Disponibilidade: o volume deve estar na mesma zona da instância EC2 (`us-west-2a`) para que a conexão seja fisicamente possível.

![Volume Criado](img/VolumeCriado.png)
*Figura 1: Volume provisionado com sucesso e disponível no console.*

Após a criação, realizei a associação (attach) do volume à instância de laboratório. O console AWS sugeriu o caminho `/dev/sdf`, que é a referência que o Linux usará para enxergar esse novo hardware.

![Associando Volume](img/VolumeAssociado.png)
*Figura 2: Processo de associação do volume à instância EC2.*

A confirmação visual no console é o primeiro passo para garantir que o hardware virtual está pronto para ser configurado.

![Confirmação de Anexo](img/ConfirmacaoAssociacao.png)
*Figura 3: Estado do volume alterado para "Em uso".*

---

## 🛠️ Passo 2: Configuração via CLI (O Desafio no Terminal)

Após anexar o volume fisicamente (virtualmente) à instância, o próximo desafio foi torná-lo utilizável pelo sistema operacional. Embora minha zona de conforto não seja o terminal Linux, utilizei a **CLI** para realizar toda a administração de discos, o que foi essencial para atestar minha capacidade de operar em ambientes de linha de comando.

O primeiro passo foi validar se o kernel reconhecia o novo hardware. Utilizei o comando `lsblk` para listar os dispositivos de bloco. Como visto abaixo, o disco de **1 GiB** aparece como `nvme1n1`, mas sem um ponto de montagem (MOUNTPOINT), indicando que ele ainda não estava pronto para armazenar dados.

![Reconhecimento do Disco via CLI](img/CLIVolumeAntes.png)
*Figura 4: O sistema reconhece o volume, mas ele ainda não possui um sistema de arquivos.*

### Preparação e Montagem do Volume
Para tornar o disco utilizável, executei a seguinte sequência de comandos técnicos:

```bash
# Formatei o volume com o sistema de arquivos ext3
sudo mkfs -t ext3 /dev/sdf

# Criei o diretório onde os dados seriam acessados
sudo mkdir /mnt/data-store

# Montei o volume no diretório criado
sudo mount /dev/sdf /mnt/data-store

# Garanti a persistência: este comando edita o arquivo /etc/fstab para que, 
# se a máquina reiniciar, o disco seja montado automaticamente.
echo "/dev/sdf /mnt/data-store ext3 defaults,noatime 1 2" | sudo tee -a /etc/fstab
```
Ou seja,

1.  **Formatação:** Criei um sistema de arquivos do tipo `ext3` no dispositivo.
2.  **Ponto de Montagem:** Criei o diretório `/mnt/data-store` para servir como porta de entrada para o disco.
3.  **Montagem:** Vinculei o hardware ao diretório criado.
4.  **Persistência (fstab):** Adicionei uma entrada no arquivo `/etc/fstab`. Este é um passo crítico: sem ele, o disco não seria montado automaticamente caso a instância fosse reiniciada.


Após os comandos, rodei novamente o `df -h` e o `lsblk` para confirmar o sucesso:

![Volume Montado com Sucesso](img/CLIVolumeCriado.png)

*Figura 5: Volume de 1G montado e operacional em /mnt/data-store.*

Feito isso eu apenas criei um arquivo .txt simples dentro do volume, para posteriormente podermos recuperar com o snapshot restaurado
```
sudo sh -c "Parabens, voce chegou ate aqui! > /mnt/data-store/file.txt"
```
---

## ☁️ Passo 3: Estratégia de Backup (Snapshots)

Com o ambiente operacional e arquivos criados, o próximo passo foi garantir a segurança da informação. Os **Snapshots do EBS** são a ferramenta ideal para isso, pois criam backups incrementais e altamente duráveis no Amazon S3.

![Criação do Snapshot](img/SnapshotCriado.png)

*Figura 6: Snapshot gerado com o status "Concluído". Este é o nosso ponto de restauração.*

---

## 🚨 Passo 4: O Teste de Fogo (Disaster Recovery)

Para simular um cenário real de desastre, forcei a exclusão do arquivo crítico utilizando o comando `rm`. Ao tentar listar o arquivo novamente, o sistema confirmou: **"No such file or directory"**.

![Simulação de Perda de Dados](img/ArquivoExcluido.png)

*Figura 7: O momento do erro — dados deletados e inacessíveis.*

### O Processo de Restauração
Para recuperar o serviço, iniciei o fluxo de **Disaster Recovery (DR)**:

1.  Acesseio o console e criei um novo volume a partir do Snapshot que havíamos tirado anteriormente.
2.  Associei este novo volume ("Restored Volume") à instância.

![Novo Volume Criado via Snapshot](img/VolumeRestauradoSnap.png)

*Figura 8: Novo volume gerado a partir do backup, herdando todos os dados originais.*

![Anexando o Volume Restaurado](img/VolumeRestauradoAssociado.png)

*Figura 9: Vinculando o volume recuperado à instância EC2.*

### Validação Final da Integridade
De volta ao terminal, criei um novo ponto de montagem (`/mnt/data-store2`) e montei o volume restaurado. Ao executar o comando `cat`, a recompensa: os dados estavam lá, íntegros e sem perdas.

![Dados Recuperados com Sucesso](img/ArquivoRestaurado.png)

*Figura 10: Validação final provando que a estratégia de DR foi bem-sucedida.*

---

## 📈 Conclusões Técnicas

Este laboratório foi uma jornada completa de administração de infraestrutura:

* **Autonomia em CLI:** Provei que, mesmo sem ser um especialista em Linux, consigo utilizar a linha de comando para resolver problemas complexos de infraestrutura e sistemas de arquivos.
* **Continuidade de Negócio:** Entendi na prática como os Snapshots reduzem o tempo de inatividade em casos de falhas.
* **Boas Práticas:** Reforcei a importância de separar o Sistema Operacional dos dados do usuário, facilitando manutenções e upgrades.
---
> **Nota técnica:** Por se tratar de um ambiente de laboratório temporário e controlado (SandBox), as informações sensíveis e IDs de recursos visíveis nas capturas de tela não foram mascarados, uma vez que todos os recursos foram encerrados imediatamente após a conclusão do desafio.
> 
**Documentado por Thiago Barbosa Carneiro**
*IT Support Technician | Cloud Computing Student*

