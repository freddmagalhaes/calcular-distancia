# Calcular Distância

Aplicação web em Flask para calcular o custo de uma rota/frete conforme a localidade, usando a API do Google Maps para distância e informações do trajeto. Também consulta marcas, modelos e anos de veículos para apoiar a estimativa.

## Tecnologias

- Python
- Flask
- Google Maps API (`googlemaps`)
- Requests
- python-dotenv

## Como rodar localmente

1. Clone o repositório e entre na pasta:

   ```bash
   git clone https://github.com/freddmagalhaes/calcular-distancia.git
   cd calcular-distancia
   ```

2. Crie e ative um ambiente virtual:

   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   ```

3. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

4. Crie um arquivo `.env` na raiz do projeto com a sua chave do Google Maps:

   ```env
   GOOGLE_MAPS_API_KEY=sua-chave-aqui
   ```

   Nunca commite o `.env` real.

5. Rode a aplicação:

   ```bash
   python app.py
   ```

6. Acesse no navegador o endereço exibido no terminal (por padrão, `http://127.0.0.1:5000/`).

## Rotas principais

- `GET/POST /` — página principal
- `GET /modelos/<codigo_marca>` — modelos de uma marca
- `GET /anos/<codigo_marca>/<codigo_modelo>` — anos de um modelo
- `POST /calcular_rota` — cálculo da rota
