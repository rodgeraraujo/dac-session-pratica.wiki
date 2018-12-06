# Aula prática
Desenvolva uma aplicação que na implementação de sua regra de negócio utilize os conceitos de SessionBeans e Objetos gerenciados pelo container.

Quanto a arquitetura da aplicação, devem ser implementados três subsistemas: um para a regra de negócio; um para implementação e acesso de tecnologias web; e, um para compartilhar informações e recursos entre os demais subsistemas.

Devem ser possível que o usuário realize as operações de CRUD para as entidades `Integrante` e `Banda`. Cada usuário pode, também, manter em tempo de execução, um conjunto de playlists com suas `Bandas` favoritas. Além disso, os usuários podem receber uma `Banda` como recomendação e essa informação será compartilhada entre todos os usuários. Haverá uma página para ser recomendada uma das Bandas.

As funcionalidades precisam estar disponíveis com UI (interface para o usuário) com um template usável. Algumas informações podem ser inseridas via `script sql`.

```
class Integrante{
    private int id;
    private String nome;
    private LocalDate dataDeNascimento;
    private CPF cpf = new CPF("");
}
class Banda{
    private int id;
    private String localDeOrigem;
    private String nomeFantasia;
    private List<Integrante> integrantes;
    private String urlDaPerfil;
}
```

# Recuperando do banco
O `script` para criação do banco.

```
CREATE TABLE integrante(
	id serial PRIMARY KEY,
	nome VARCHAR(50),
        dataDeNascimento DATE,
	CPF VARCHAR(15)
);

CREATE TABLE banda(
	id SERIAL PRIMARY KEY,
	localDeOrigem VARCHAR(100),
	nomeFantasia VARCHAR(100)
);
CREATE TABLE integrante_banda(
	id_banda int,
	id_integrante int,
	FOREIGN KEY (id_banda) REFERENCES banda(id) ON DELETE RESTRICT,
	FOREIGN KEY (id_integrante) REFERENCES integrante(id) ON DELETE RESTRICT,
	PRIMARY KEY(id_banda,id_integrante)
);
```