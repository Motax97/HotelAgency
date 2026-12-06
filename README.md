# 🏨 HotelAgency

Aplicação web desenvolvida em **Flask** para a gestão e reserva de quartos numa unidade hoteleira. O sistema oferece uma experiência completa tanto para os hóspedes como para a administração do hotel, integrando reservas, pagamentos, pedidos de serviço e análise de satisfação.

---

## ✨ Funcionalidades Principais

* **🛏️ Reserva de Quartos:** Pesquisa de disponibilidade e reserva intuitiva de quartos.
* **📋 Consulta de Reservas:** Visualização e gestão do histórico e estado das reservas efetuadas.
* **💳 Pagamentos:** Processamento e registo seguro de pagamentos associados às estadias.
* **⭐ Sistema de Feedback:** Avaliação e comentários dos hóspedes sobre a experiência e os quartos.
* **📊 Dados Estatísticos de Consumo:** Painel analítico com métricas e estatísticas detalhadas dos feedbacks de cada quarto.
* **🛎️ Efetuar Pedidos:** Solicitação de serviços adicionais (ex.: serviço de quartos, limpeza, manutenção) durante a estadia.
* **💬 Chat Integrado:** Canal de comunicação direto e em tempo real entre os hóspedes e a receção/suporte do hotel.

---

## 📸 Capturas de Ecrã

*(Substitua os caminhos abaixo pelas imagens reais guardadas na pasta do seu repositório, por exemplo `docs/imagens/`)*

| Página Inicial e Reservas | Painel de Estatísticas |
| :---: | :---: |
| ![Página Inicial](caminho/para/imagem_reservas.png) | ![Estatísticas](caminho/para/imagem_estatisticas.png) |

| Chat e Pedidos | Pagamentos e Feedback |
| :---: | :---: |
| ![Chat](caminho/para/imagem_chat.png) | ![Pagamentos](caminho/para/imagem_pagamentos.png) |

---

## 🛠️ Tecnologias Utilizadas

* **Back-end:** Python, Flask
* **Front-end:** HTML5, CSS3, JavaScript *(adicione Bootstrap/Tailwind se aplicável)*
* **Base de Dados:** SQLite / PostgreSQL *(ajuste consoante a base de dados utilizada)*

---

## 🚀 Como Executar o Projeto Localmente

1. **Clonar o repositório:**
   ```bash
   git clone https://github.com
   cd HotelAgency
   ```

2. **Criar e ativar um ambiente virtual:**
   ```bash
   # Windows
   python -m venv venv
   venv\Scripts\activate

   # macOS / Linux
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Instalar as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Executar a aplicação:**
   ```bash
   flask run
   ```
   *(Ou `python app.py`, dependendo da estrutura do seu ficheiro principal)*

5. **Aceder no navegador:**
   Abra `http://127.0.0.1:5000`

---

## 📁 Estrutura Recomendada para as Imagens

Para que as fotografias apareçam corretamente no GitHub, crie uma pasta no seu projeto (por exemplo, `static/screenshots/` ou `docs/img/`), coloque lá os ficheiros `.png` ou `.jpg` e atualize os links na secção **Capturas de Ecrã** acima.

---

## 📄 Licença

Este projeto foi desenvolvido para fins académicos/profissionais. Sinta-se à vontade para explorar e contribuir.
