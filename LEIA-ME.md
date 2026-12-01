# Neadinho Turbo Racing no GitHub Pages

O jogo fica hospedado de graça no GitHub Pages. Quem abrir o link joga direto no navegador, no celular ou no PC.
O modo online funciona para todos que abrirem o link: não precisa de conta no GitHub para jogar.
As salas aceitam até 10 jogadores, e quem joga pelo link do GitHub entra nas mesmas salas de quem joga pelo site da Netlify (é só usar o mesmo código).

## Pelo celular (sem computador)

1. Entre em github.com, crie uma conta (se ainda não tiver) e toque em **New repository**.
   - Nome: por exemplo `neadinho-racing`
   - Marque **Public** e marque **Add a README file**
   - Toque em **Create repository**
2. No repositório, abra **Settings → Pages** e em **Source** escolha **GitHub Actions**.
3. Volte para a página do repositório, toque em **Add file → Upload files** e envie os dois arquivos
   `jogo-parte1.zip` e `jogo-parte2.zip` (estão dentro deste kit). Toque em **Commit changes**.
4. Toque em **Add file → Create new file**. No nome do arquivo escreva exatamente:
   `.github/workflows/publicar.yml`
   Abra o arquivo `publicar.yml` deste kit, copie todo o texto e cole no GitHub. Toque em **Commit changes**.
5. Abra a aba **Actions** e espere o "Publicar o jogo" ficar com o sinal verde (1 a 3 minutos).
6. O link do jogo fica assim: `https://SEU-USUARIO.github.io/neadinho-racing/`
   (também aparece em **Settings → Pages**).

## Pelo computador

Descompacte este kit e envie tudo para o repositório (inclusive a pasta `.github`).
Depois faça os passos 2, 5 e 6.

## Atualizar o jogo

Envie os novos `jogo-parte1.zip` e `jogo-parte2.zip` por cima dos antigos (Upload files).
O site é publicado de novo sozinho em poucos minutos.
