# 🎓 Sistema E-learning com Django

Este projeto é um **sistema web de cursos online**, desenvolvido em **Django**, como parte da disciplina de **POO2**, com foco em **padrões de projeto** (Factory, Strategy, Observer e Singleton).  
O objetivo é demonstrar a aplicação prática de conceitos de **Programação Orientada a Objetos** em um ambiente web moderno.

---

## 🚀 Tecnologias Utilizadas

- **Python 3.10+**
- **Django 5+**
- **SQLite e PostgreSQL**
- **HTML + Bootstrap/Tailwind**
- **Makefile** para automação de comandos

---

## ⚙️ Configuração do Ambiente

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/FrancimarAlexandre/Programacao-Orientada-a-objetos-2.git
   cd Programacao-Orientada-a-objetos-2/projeto/
   ```

2. **Crie e ative o ambiente virtual:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Instale as dependências:**
   ```bash
   make install
   ```

4. **Aplique as migrações do banco:**
   ```bash
   make migrate
   ```

5. **Crie um superusuário (admin):**
   ```bash
   make superuser
   ```

6. **Rode o servidor local:**
   ```bash
   make run
   ```

---

## 🧰 Comandos Disponíveis via Makefile

| Comando | Descrição |
|----------|------------|
| `make install` | Instala todas as dependências listadas em `requirements.txt` |
| `make migrate` | Cria e aplica migrações do banco de dados |
| `make superuser` | Cria um usuário administrador no Django |
| `make run` | Inicia o servidor local (localhost:8000) |
| `make test` | Executa os testes automáticos |
| `make clean` | Remove caches e arquivos temporários `.pyc` |
| `make collectstatic` | Coleta os arquivos estáticos do Django |
| `make help` | Exibe a lista de comandos disponíveis |

---

## 🧩 Estrutura do Projeto

```
elearning/
├── manage.py
├── Makefile
├── requirements.txt
├── cursos/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── services/
│       ├── factory.py
│       ├── observer.py
│       ├── progresso_strategy.py
│       └── email_service.py
└── usuarios/
    ├── models.py
    ├── views.py
    └── forms.py
```

---

## 🧠 Padrões de Projeto Aplicados

- **Factory Method** → Criação de usuários (`Aluno`, `Professor`)
- **Strategy** → Estratégias de cálculo de progresso do aluno
- **Observer** → Notificações automáticas para novos cursos
- **Singleton** → Serviço único de envio de e-mails

---

## 💡 Dica para Desenvolvimento

Durante o desenvolvimento, use:
```bash
make run
```
Isso mantém o servidor ativo com hot reload do Django.

Para limpar o projeto:
```bash
make clean
```

---

## 👨‍💻 Autor
**Francimar Alexandre de Oliveira Dantas**  
Disciplina: *Programação Orientada a Objetos II* 
Professor: DR. FABRICIO VALE DE AZEVEDO GUERRA 
Instituição: SISTEMAS DE INFORMAÇÃO/CERES - CAICÓ - BACHARELADO 

---

> 🧾 **Licença:** Este projeto é de uso acadêmico e pode ser reutilizado livremente com os devidos créditos.
