<html><body>
<!--StartFragment-->
  | Instituto Federal de Educação, Ciência e Tecnologia do Maranhão
-- | --
Curso: Ciência da Computação
Turma: BCC-VII
Disciplina: Redes de Computadores II
Professor: Paulo Henrique S. Barbosa
Aluno: Willame Mouzinho

<!--EndFragment-->
</body>
</html>Logo do IFMA 	Instituto Federal de Educação, Ciência e Tecnologia do Maranhão
Curso: Ciência da Computação
Turma: BCC-VII
Disciplina: Redes de Computadores II
Professor: [Paulo Henrique S. Barbosa](https://github.com/agenteph)
Aluno: [Willame Mouzinho](https://github.com/willamemouzinho)

- Baixe o Windows Server 2016 [aqui](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2016)
- Baixe a Máquina Virtual [aqui](https://www.virtualbox.org/)

- Siga as instruções do link, o exemplo usado é Linux porém é só trocar pelo Windows Server, escolha desktop experience [link](https://tecnoblog.net/responde/como-criar-uma-maquina-virtual-virtualbox)
![image](https://github.com/Thilaq/Redes-2-Windows-Server/assets/84451644/5415e4b1-394b-4c82-8b68-6e9c4790ac44)


- Configure, clique em Configurações > Redes, clique em 'Conectado a' e mude para 'Placa em Modo Bridge' > Avançado, clique em 'Modo Promíscuo' e escolha 'Permitir Tudo'.
![image](https://github.com/Thilaq/Redes-2-Windows-Server/assets/84451644/33eda463-dcb3-412c-8b69-18cfb407ad04)
![image](https://github.com/Thilaq/Redes-2-Windows-Server/assets/84451644/51c8636e-0520-4f32-8d85-88297003e9f7)
![image](https://github.com/Thilaq/Redes-2-Windows-Server/assets/84451644/fc31f5e6-0a06-46f0-a1f7-cadd5425107c)

- Inicie a Máquina Virtual com Windows Server
- Espere a Instalação
![image](https://github.com/Thilaq/Redes-2-Windows-Server/assets/84451644/51ad786b-fe55-4e89-9c89-3e1305f102f5)

- Abra o Server Manager 
![image](https://github.com/Thilaq/Redes-2-Windows-Server/assets/84451644/bfb22cce-573b-417d-ad0f-cc6ddd5d4f79)

- Selecione Local Server
- Clique em IPV4 address...>Ethernet>Properties>Internet Protocol
![image](https://github.com/Thilaq/Redes-2-Windows-Server/assets/84451644/a70898dd-c929-46e3-8370-855751aae165)
![image](https://github.com/Thilaq/Redes-2-Windows-Server/assets/84451644/ea9417cf-5d7e-4144-94c6-7abba666e70a)

- Coloque Manualmente os seguintes
IP address: 10.0.0.14
Subnet mask: 255.0.0.0
Default gateway: 10.0.0.1
Preferred DNS server: 127.0.0.1
Alternate DNS server: 1.1.1.1

![image](https://github.com/Thilaq/Redes-2-Windows-Server/assets/84451644/873316e3-181f-4eb4-a416-75ebdc0c2f21)






