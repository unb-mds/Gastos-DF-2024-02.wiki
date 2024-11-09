## 4. Guia de Configuração e Execução

**Descrição**: Explica como clonar, configurar e rodar o projeto localmente.

### Pré-requisitos:
Executar o arquivo `requirements.txt`, fazendo o download das tecnologias necessárias.

### Passos para configuração:
Copiar código

# Clone o repositório
git clone https://github.com/usuario/repositorio.git

# Navegue para o diretório do projeto
cd repositorio

# Crie um ambiente virtual
python -m venv venv

# Ative o ambiente virtual
source venv/bin/activate  # No Windows: venv\Scripts\activate

# Instale as dependências
pip install -r requirements.txt

# Inicie o servidor
flask run

URL local para acessar a aplicação: http://localhost:5000.
