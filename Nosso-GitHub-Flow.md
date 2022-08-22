Para o nosso desenvolvimento vamos seguir a seguinte regras para o controle de versão da aplicação, temos como base o GitHub Flow, porém com algumas modificações, veja abaixo:

![IRPFStonks_GithubFlow](https://user-images.githubusercontent.com/5240816/186036357-03df53d0-7e2a-4a83-afc2-49da78871df8.png)


- `MASTER`: Este é o nosso branch de produção, vai **SOMENTE** conter commits de versões em produção da aplicação.
- `HOTFIX`: Este branch é temporário, somente existira pelo tempo necessário para se fazer correções de versões em produção da aplicação. Este brach deve sempre ser criado a partir do branch `MASTER` e precisará de um `PULL REQUEST` para a ser integrado ao branch `MASTER`. Horfix branches precisam ser nomeados a seguinte forma: `hotfix/<us_number>`
- `DEVELOP`: Este será um branch permanente, e conterá versões em teste da aplicação, os commits do branch master, exceto o `HOTFIX` branch, vem deste branch primariamente.
- `FEATURE`: São branches em que o dev team esta trabalhando em novas funcionalidades, pode-se ter vários branches features, eles tem que ser nomeados a seguinte forma: `feature/<us_number>`. Estes braches deve sempre ser criado a partir do branch `MASTER` e precisará de um `PULL REQUEST` para a ser integrado ao branch `MASTER`.



