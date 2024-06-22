<table>
  <tr>
    <td>
      <img height="180" src="https://noticiasconcursos.com.br/wp-content/uploads/2018/09/ifma.jpg" alt="Logo do IFMA" />
    </td>
    <td>
      <table>
        <tr><td>Instituto Federal de Educação, Ciência e Tecnologia do Maranhão</td></tr>
        <tr><td>Curso: Ciência da Computação</td></tr>
        <tr><td>Turma: BCC-VII</td></tr>
        <tr><td>Disciplina: Sistemas Distribuídos</td></tr>
        <tr><td>Professor: <a href="https://github.com/agenteph">Paulo Henrique S. Barbosa</a></td></tr>
        <tr><td>Alunos: Adrian Mouzinho e Willame Mouzinho</td></tr>
        <tr><td>Matrícula: 20211BCC0008</td></tr>
      </table>
    </td>
  </tr>
</table>

# Montagem NFS

## Introdução

O NFS (Network File System) é um protocolo de sistema de arquivos distribuído que permite a montagem de diretórios remotos em seu servidor. Isso facilita o gerenciamento e o uso de espaço de armazenamento localizado em outro lugar, permitindo que múltiplos clientes acessem e gravem dados nesse espaço. O NFS é eficiente e bem-sucedido em cenários onde o compartilhamento de recursos é necessário de forma contínua.

Neste tutorial, você aprenderá a instalar os softwares necessários para habilitar a funcionalidade NFS no Ubuntu 22.04, configurar um servidor e cliente NFS, e montar o compartilhamento remoto.

## Tutorial Usando Cabo

## Passo 1 — Instalando os Componentes Necessários

### No Servidor

Primeiro, instale o pacote `nfs-kernel-server`, que permite compartilhar diretórios:

```bash
sudo apt update
sudo apt install nfs-kernel-server
```

### No Cliente

No cliente, instale o pacote `nfs-common`, que fornece a funcionalidade NFS sem os componentes do servidor:

```bash
sudo apt update
sudo apt install nfs-common
```

## Passo 2 — Criando Diretórios de Compartilhamento no Servidor

Crie um diretório de compartilhamento no servidor:

```bash
sudo mkdir -p /var/nfs/share
```

Mude a propriedade do diretório para `nobody:nogroup`, já que o NFS traduz operações de root para essas credenciais por segurança:

```bash
sudo chown nobody:nogroup /var/nfs/share
```

## Passo 3 — Configurando Exportações NFS no Servidor

Abra o arquivo `/etc/exports` para configurar o compartilhamento:

```bash
sudo nano /etc/exports
```

Adicione a seguinte linha para compartilhar o diretório, substituindo `192.168.0.2` pelo IP do cliente:

```plaintext
/var/nfs/share    192.168.0.2(rw,sync,no_subtree_check)
```

- **rw**: Permite leitura e escrita no volume.
- **sync**: Garante que as mudanças sejam gravadas no disco antes de responder, criando um ambiente mais estável e consistente.
- **no_subtree_check**: Desativa a verificação de subárvore, prevenindo problemas quando arquivos são renomeados enquanto estão abertos por um cliente.

Salve e feche o arquivo, e reinicie o servidor NFS:

```bash
sudo /etc/init.d/nfs-kernel-server restart
sudo /etc/init.d/nfs-kernel-server status
```
![](https://github.com/adrianmouzinho/nfs-tutorial/blob/main/.github/nfs-server-status.png)

## Passo 4 — Ajustando o Firewall no Servidor

Abra a porta 2049 no firewall para permitir o tráfego NFS do cliente:

```bash
sudo ufw allow from 192.168.0.2 to any port nfs
```

Verifique a alteração:

```bash
sudo ufw status
```
![](https://github.com/adrianmouzinho/nfs-tutorial/blob/main/.github/nfs-server-firewall.png)

Você deve ver que o tráfego na porta 2049 está permitido apenas para o IP do cliente.

## Passo 5 — Criando Pontos de Montagem e Montando Diretórios no Cliente

Crie um diretório para montar o compartilhamento no cliente:

```bash
sudo mkdir -p /nfs/share
```

Monte o compartilhamento usando o endereço IP do servidor:

```bash
sudo mount 192.168.0.1:/var/nfs/share /nfs/share
```

Verifique se o compartilhamento foi montado com sucesso:

```bash
df -h
```

![](https://github.com/adrianmouzinho/nfs-tutorial/blob/main/.github/cliente-01.png)

## Passo 6 — Testando o Acesso NFS

Para testar o acesso ao compartilhamento, escreva arquivos de diferentes tamanhos nele. Por exemplo, crie arquivos de 1MB, 10MB, 50MB, 100MB, 1GB, 5GB e 10GB para verificar se o acesso está funcionando corretamente.

Comando exemplo de cópia com status:

```bash
sudo time rsync -avh --info=progress2 --stats arquivo-origem pasta-destino
```

Copiando arquivos do cliente para o servidor com status:

```bash
sudo time rsync -avh --info=progress2 --stats ./file1MB /nfs/share
```
![](https://github.com/adrianmouzinho/nfs-tutorial/blob/main/.github/cliente-02.png)

```bash
sudo time rsync -avh --info=progress2 --stats ./file10MB /nfs/share
```
![](https://github.com/adrianmouzinho/nfs-tutorial/blob/main/.github/cliente-03.png)

```bash
sudo time rsync -avh --info=progress2 --stats ./file50MB /nfs/share
```
![](https://github.com/adrianmouzinho/nfs-tutorial/blob/main/.github/cliente-04.png)

```bash
sudo time rsync -avh --info=progress2 --stats ./file100MB /nfs/share
```
![](https://github.com/adrianmouzinho/nfs-tutorial/blob/main/.github/cliente-05.png)

```bash
sudo time rsync -avh --info=progress2 --stats ./file1GB /nfs/share
```
![](https://github.com/adrianmouzinho/nfs-tutorial/blob/main/.github/cliente-06.png)

```bash
sudo time rsync -avh --info=progress2 --stats ./file5GB /nfs/share
```
![](https://github.com/adrianmouzinho/nfs-tutorial/blob/main/.github/cliente-07.png)

```bash
sudo time rsync -avh --info=progress2 --stats ./file10GB /nfs/share
```
![](https://github.com/adrianmouzinho/nfs-tutorial/blob/main/.github/cliente-08.png)

## Tutorial Usando Wi-fi

Repita o processo feito com cabo, fazendo algumas alterações.

### No Servidor

Alterar o novo endereço IP do cliente no arquivo /etc/exports:

```bash
/var/nfs/share    192.168.1.138(rw,sync,no_subtree_check)
```

Alterar o UFW para permitir o tráfego NFS na porta 2049 a partir do novo IP do cliente:

```bash
sudo ufw allow from 192.168.1.138 to any port nfs
```

### No Cliente

Criaremos um novo diretório para nossa montagem no cliente:

```bash
sudo mkdir -p /nfs/share2
```

Vamos montar o compartilhamento usando o novo endereço IP do nosso servidor:

```bash
sudo mount 192.168.1.141:/var/nfs/share /nfs/share2
```

Copiando arquivos do cliente para o servidor com status:

```bash
sudo time rsync -avh --info=progress2 --stats ./file1MB /nfs/share2
```
![](https://github.com/adrianmouzinho/nfs-tutorial/blob/main/.github/cliente-09.png)

```bash
sudo time rsync -avh --info=progress2 --stats ./file10MB /nfs/share2
```
![](https://github.com/adrianmouzinho/nfs-tutorial/blob/main/.github/cliente-10.png)

```bash
sudo time rsync -avh --info=progress2 --stats ./file50MB /nfs/share2
```
![](https://github.com/adrianmouzinho/nfs-tutorial/blob/main/.github/cliente-11.png)

```bash
sudo time rsync -avh --info=progress2 --stats ./file100MB /nfs/share2
```
![](https://github.com/adrianmouzinho/nfs-tutorial/blob/main/.github/cliente-12.png)

```bash
sudo time rsync -avh --info=progress2 --stats ./file1GB /nfs/share2
```
![](https://github.com/adrianmouzinho/nfs-tutorial/blob/main/.github/cliente-13.png)

```bash
sudo time rsync -avh --info=progress2 --stats ./file5GB /nfs/share2
```
![](https://github.com/adrianmouzinho/nfs-tutorial/blob/main/.github/cliente-14.png)



