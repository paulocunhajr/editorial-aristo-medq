# Desenvolvimento remoto — Editorial Aristo MedQ

Site editorial estático com index.html, Aristo/, MedQ/ e arquivos de controle; sem package.json ou pipeline de build encontrado.

A imagem Python 3.12 + Node 24 é proposta para preview local e suporte ao Dotfiles privado da conta (Codex, Claude, gh, Git LFS). Não duplica a instalação dos agentes. Nenhum servidor inicia automaticamente.

Após criar um Codespace desta branch, confira `codex --version`, `claude --version` e autentique cada CLI se necessário. Para preview manual:

```bash
python3 -m http.server 8000 --bind 0.0.0.0
``

Não publicar conteúdo nem alterar aprovações editoriais. Este repositório já é público: não adicionar dados privados, credenciais ou material não aprovado. Mantenha a porta privada.

Não usar credenciais de produção, não executar deploy, não publicar portas. Nenhuma alteração de permissões, workflows ou código da aplicação. A imagem e o preview ainda precisam ser validados em Codespace real; esta PR não autoriza merge.
