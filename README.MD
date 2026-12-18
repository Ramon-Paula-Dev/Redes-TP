# HTTP em C com sockets

Projeto didático de redes com dois executáveis. O [servidor](Servidor/servidor.c) responde a GET na porta 8080. O [cliente](cliente/cliente.c) recebe uma URL e salva o conteúdo no diretório de execução.

## Teste local

Em Linux com GCC e Make, use uma pasta isolada com arquivos de demonstração. Não exponha o servidor à internet.

```sh
make
mkdir -p demo-http
echo 'Teste HTTP' > demo-http/exemplo.txt
./meu_servidor demo-http/
```

Em outro terminal, na raiz do projeto:

```sh
./meu_navegador http://localhost:8080/exemplo.txt
cmp demo-http/exemplo.txt exemplo.txt
./meu_navegador http://localhost:8080/inexistente.txt
```

O primeiro pedido deve retornar o arquivo. Se as cópias coincidirem, cmp termina sem imprimir diferenças. O segundo pedido testa a resposta 404. Para testar a listagem, acesse a raiz sem um index.html. Encerre o servidor com Ctrl+C. Em uma cópia descartável, use `make clean` para remover os executáveis.
