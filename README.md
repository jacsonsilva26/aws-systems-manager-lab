🏆 Objetivo do Laboratório

Este laboratório tem como objetivo:

Praticar o uso do AWS Systems Manager para gerenciar instâncias EC2.

Subir e testar uma aplicação web simples usando PHP e CSS.

Ao final, você será capaz de:

Verificar configurações e permissões de instâncias.

Executar tarefas em vários servidores simultaneamente.

Atualizar configurações ou definições da aplicação.

Acessar a linha de comando numa instância sem SSH.

Deploy de aplicação PHP + CSS e teste via navegador.

✅ Pré-requisitos

Conta AWS com permissões para EC2 e Systems Manager.

Instâncias EC2 com Apache/Nginx e PHP instalados.

AWS CLI configurada localmente (opcional).

Código da aplicação PHP + CSS pronto para deploy.

🗂 Estrutura do Laboratório
AWS Systems Manager

Managed Instances: instâncias registradas no Systems Manager.

Run Command: executar comandos em múltiplas instâncias.

Session Manager: acesso seguro à linha de comando sem SSH.

State Manager / Automation: atualizar configurações da aplicação.

Aplicação Web

Subida da aplicação na pasta padrão do servidor web (/var/www/html).

Ajuste de permissões e propriedades dos arquivos.

Teste da aplicação via navegador usando IP público da instância.

📋 Checklist de Atividades

 Verificar permissões IAM da instância EC2

 Listar instâncias gerenciadas no Systems Manager

 Executar comandos simples (uptime, df -h) com Run Command

 Subir aplicação PHP + CSS para a instância

 Ajustar permissões (chmod, chown)

 Reiniciar servidor web (systemctl restart apache2/httpd)

 Testar aplicação no navegador via IP público

 Atualizar configurações da aplicação com Automation Documents

💻 Comandos Úteis
# Listar instâncias gerenciadas
aws ssm describe-instance-information

# Executar comando em todas as instâncias
aws ssm send-command \
    --targets "Key=instanceIds,Values=i-1234567890abcdef0" \
    --document-name "AWS-RunShellScript" \
    --comment "Verificando uptime" \
    --parameters 'commands=["uptime"]'

# Acessar instância via Session Manager
aws ssm start-session --target i-1234567890abcdef0

# Subir aplicação PHP via SCP
scp -i "sua-chave.pem" -r ./meu-site/* ec2-user@IP_DA_INSTANCIA:/var/www/html/

# Ajustar permissões e dono dos arquivos
sudo chown -R apache:apache /var/www/html
sudo chmod -R 755 /var/www/html

# Reiniciar servidor web (Apache)
sudo systemctl restart httpd

# Reiniciar servidor web (Nginx)
sudo systemctl restart nginx
🖼 Screenshots / Resultados

Adicione aqui imagens do console AWS, da aplicação funcionando no navegador ou de comandos executados.
Exemplo:

📂 Estrutura da Aplicação Exemplo
meu-site/
│
├─ index.php
├─ style.css
├─ assets/
│   ├─ logo.png
│   └─ script.js
└─ pages/
    ├─ about.php
    └─ contact.php

Exemplo de index.php:

<?php
echo "<h1>Bem-vindo ao laboratório AWS + PHP</h1>";
?>
<link rel="stylesheet" href="style.css">
📖 Aprendizados

Gerenciamento centralizado de instâncias com AWS Systems Manager.

Acesso seguro via Session Manager sem necessidade de SSH.

Automação de tarefas com Run Command e State Manager.

Deploy de aplicações PHP + CSS em instâncias EC2.

Teste e monitoramento da aplicação via navegador.

🔗 Referências

AWS Systems Manager Documentation

AWS CLI Reference - SSM

Deploy PHP no Apache Linux
