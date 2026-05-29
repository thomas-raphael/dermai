[README.md](https://github.com/user-attachments/files/28372611/README.md)
# DermAI — Protótipo Interativo

App web de análise dermatológica com IA. Protótipo de validação para o programa eLab/USP.

## Telas incluídas

- **Landing** — apresentação do produto e CTAs
- **Nova análise** — upload de foto + questionário interativo
- **Animação de análise** — tela de loading com passos animados
- **Relatório** — resultado completo com achados, recomendações e histórico
- **Dashboard** — painel da paciente com histórico e estatísticas

## Como subir no GitHub Pages

1. Crie um repositório no GitHub (pode ser público ou privado com Pages habilitado)
2. Faça upload do arquivo `index.html`
3. Vá em **Settings → Pages → Source → main / root**
4. Em ~1 minuto seu site estará em `https://seuusuario.github.io/dermai`

## Estrutura

```
dermai/
└── index.html   ← tudo em um único arquivo
```

Nenhuma dependência para instalar. Abre diretamente no browser.

## Para colaborar

- Use o GitHub web editor (edite `index.html` direto no browser)
- Ou clone, edite localmente, e faça push
- Cada push atualiza o site automaticamente

## Próximos passos (funcional)

- [ ] Conectar Supabase (auth + storage)
- [ ] Edge Function com Claude API para análise real
- [ ] Deploy no Vercel com domínio personalizado
