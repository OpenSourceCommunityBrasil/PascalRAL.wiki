# Guia de contribuição do PascalRAL
[Home](home) \> [Guia de contribuição do PascalRAL](guia-contribuicao) \> Passo-a-passo para fazer um Pull Request

# Passo-a-passo para realizar um Pull Request

Para fazer um Pull Request para contribuir com o projeto, é simples, só seguir os passos abaixo:

1) Primeiro é necessário fazer um Fork do repositório, pra isso clique no botão `fork` na capa do repositório:
<img width="1235" height="302" alt="image" src="https://github.com/user-attachments/assets/86e5a403-1d3c-46b6-9f9a-5ff9b3a44842" />

2) Na próxima tela, você desmarca a opção de copiar somente o `master` para copiar todos os branches e clica no botão `Create Fork`
<img width="820" height="599" alt="image" src="https://github.com/user-attachments/assets/67e24d6c-17cf-430c-abed-c47db7b69131" />

3) Após alguns minutos seu fork será criado e você será redirecionado pra ele, se não te redirecionar automaticamente acesse o link dele que geralmente é no formato `github.com/seuusuario/nomedoseufork`, por exemplo: `github.com/mobius1qwe/PascalRAL`

4) No seu fork, você faz o clone do código pela sua ferramenta preferida de operar repositórios GIT.
<img width="1222" height="685" alt="image" src="https://github.com/user-attachments/assets/1a342b24-c0c2-4b43-be8d-3b149a3f8167" />

5) Na sua ferramenta de operar GIT, escolha o branch `dev` e lembre de adicionar a opção `--recursive` para poder trazer todos os submódulos, segue exemplo abaixo no TortoiseGIT:
<img width="630" height="440" alt="image" src="https://github.com/user-attachments/assets/7eb0c985-4b49-4a5a-9366-8ac66322c1ed" />

6) Com o código do seu fork na sua máquina, você faz as alterações localmente, faz o `commit` e `push` para seu fork e então você vai no seu fork e abre o Pull Request, pode fazer diretamente pela sua ferramenta de manipular GIT, ou pode fazer pelo site do github como mostra na imagem abaixo:
<img width="1214" height="696" alt="image" src="https://github.com/user-attachments/assets/e5585590-f8ac-4364-9443-075a7f94c07c" />

7) Na última tela, digite a mensagem do Pull Request, confira se o branch dev está escolhido no destino do repositório principal e você está pegando do seu branch dev local para então confirmar o PR.

8) Se tiver tudo certo, vai aparecer o Pull Request no repositório principal e daí só aguardar o código ser revisado e então iremos integrar no código do repositório.

Pronto! Você acabou de virar um colaborador do projeto.
