# Pires Media: landing page

Site estático, sem etapa de build. Para ver, abra `public/index.html` no navegador.

- **Contatos:** preencha `CONTATO` (WhatsApp, e-mail e Instagram) no script de `public/index.html`.
- **Trabalhos:** cole os links dos posts do Instagram em `TRABALHOS`. A seção aparece sozinha.
- **Depoimentos:** preencha `DEPOIMENTOS`, só com clientes reais. A seção aparece sozinha.
- **Domínio novo:** troque o endereço em `og:url` e `og:image`, no início do arquivo.
- **Área do cliente:** ponha o endereço do web app em `ACESSO`. Enquanto estiver vazio, "Já sou cliente" abre `public/entrar.html`.
- **Cores:** ficam no início do `<style>`, em `:root`.
- **Deploy:** a Vercel publica a pasta `public`, conforme o `vercel.json`.
