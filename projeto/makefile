# 🧩 Variáveis
PYTHON := python3
MANAGE := $(PYTHON) manage.py

# 📦 Instalar dependências
install:
	pip install -r requirements.txt

# 🧱 Criar e aplicar migrações
migrate:
	$(MANAGE) makemigrations
	$(MANAGE) migrate

# 🧑‍💻 Criar superusuário
superuser:
	$(MANAGE) createsuperuser

# 🚀 Rodar o servidor local
run:
	$(MANAGE) runserver

# 🧪 Rodar testes
test:
	$(MANAGE) test

# 🧹 Limpar cache, pyc e migrações antigas
clean:
	find . -name "__pycache__" -exec rm -rf {} +
	find . -name "*.pyc" -delete

# 🧰 Coletar arquivos estáticos
collectstatic:
	$(MANAGE) collectstatic --noinput

# 📘 Mostrar comandos disponíveis
help:
	@echo "Comandos disponíveis:"
	@echo "  make install        -> Instala dependências"
	@echo "  make migrate        -> Cria e aplica migrações"
	@echo "  make superuser      -> Cria superusuário"
	@echo "  make run            -> Roda o servidor"
	@echo "  make test           -> Executa testes"
	@echo "  make clean          -> Limpa cache e arquivos temporários"
	@echo "  make collectstatic  -> Coleta arquivos estáticos"
