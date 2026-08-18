# 🌱 Agro Forte, Futuro Sustentável

Site educativo completo sobre o equilíbrio entre produção agrícola e sustentabilidade ambiental no Brasil.

**Tema:** Agro forte, futuro sustentável: equilíbrio entre produção e meio ambiente.

---

## 🚀 Como ver o site

### Opção 1 – Local
1. Baixe ou clone o repositório
2. Abra o arquivo `index.html` no navegador

### Opção 2 – GitHub Pages (recomendado)
Após fazer o push e ativar o Pages, o site ficará disponível em:

```
https://SEU-USUARIO.github.io/agro-forte-sustentavel/
```

---

## 📦 O que o site contém

- Hero com slogan e dados-chave do agronegócio
- Seção **Produção Agrícola** (PIB, exportações, commodities)
- Seção **Sustentabilidade** (precisão, irrigação, drones, energia)
- Seção **Desafios Ambientais**
- Seção **Soluções e Futuro** (ILPF, regenerativa, tecnologia)
- **Calculadora de Impacto** interativa
- **Quiz** com 5 perguntas e pontuação
- Formulário de contato
- Design 100% responsivo

---

## ⚙️ CI/CD com GitHub Actions

Este projeto já possui pipeline de **Integração e Entrega Contínua**.

### O que o workflow faz

Arquivo: `.github/workflows/deploy.yml`

1. **Validate** (validação)
   - Verifica se o `index.html` existe
   - Valida tags HTML essenciais
   - Mostra tamanho e linhas do arquivo

2. **Deploy** (publicação)
   - Faz upload dos arquivos
   - Publica automaticamente no **GitHub Pages**

### Quando roda
- Automaticamente a cada `push` na branch `main`
- Também pode ser executado manualmente (Actions → Run workflow)

### Como ativar o GitHub Pages (primeira vez)

1. Vá em **Settings** → **Pages**
2. Em **Source**, escolha **GitHub Actions**
3. Salve
4. Faça um push ou rode o workflow manualmente

Pronto! O site será atualizado sozinho a cada alteração.

---

## 🛠️ Como publicar no seu GitHub

```bash
# 1. Clone ou entre na pasta
cd agro-forte-site

# 2. Conecte ao seu repositório (troque SEU-USUARIO)
git remote add origin https://github.com/SEU-USUARIO/agro-forte-sustentavel.git

# 3. Envie
git push -u origin main
```

Depois ative o Pages conforme as instruções acima.

---

## 🎨 Tecnologias

- HTML5 + CSS3 + JavaScript (vanilla)
- Google Fonts (Inter + Playfair Display)
- GitHub Actions (CI/CD)
- GitHub Pages (hospedagem)

---

## 📚 Fontes de referência

Embrapa • CNA • Cepea/USP • MapBiomas • WWF Brasil

---

**Projeto educacional • 2026**  
Desenvolvido com 💚 para educação ambiental
