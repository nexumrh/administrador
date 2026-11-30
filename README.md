# DATACON ADMINISTRADOR

Portal do **ADMINISTRADOR** do DATACON: https://nexumrh.github.io/administrador/

Quem entra: o administrador e o financeiro da empresa (e-mail + senha). Quem tentar entrar com outro perfil vê o endereço do portal certo.

O vendedor e o gerente registram a venda; ela vai para a fila do **DATACON CAIXA** (sistema separado), que faz a cobrança e dá a baixa.

Este repositório não tem código próprio: o site é o sistema [DATACON](https://github.com/nexumrh/datacon) montado no modo portal
(`VITE_PORTAL=admin`). Toda correção feita no DATACON chega aqui sozinha (publicação automática todo dia e a cada envio;
para publicar na hora: Actions → Portal → Run workflow).

Antes da 1ª vez: Settings → Pages → Source = **GitHub Actions**.

| Portal | Endereço |
|---|---|
| Admin master | https://nexumrh.github.io/admin-master/ |
| Administrador | https://nexumrh.github.io/administrador/ |
| Gerente | https://nexumrh.github.io/gerente-datacon/ |
| Vendedor | https://nexumrh.github.io/vendedor-datacon/ |
| Caixa | https://nexumrh.github.io/datacon-caixa/ |
