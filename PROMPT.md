═══════════════════════════════════════════════════════════════════════════════
                     IA BEAUTY 6.0 - PROMPT FINAL CORRETO
              CÂMERA DETECTA LADO → USA PARA BUSCAR PROTOCOLO CERTO
═══════════════════════════════════════════════════════════════════════════════

🎯 OBJETIVO ABSOLUTO:
1. CÂMERA detecta qual lado da sobrancelha é mais alto (RESULTADO CRÍTICO!)
2. QUIZ coleta 4 respostas
3. **USA O LADO DETECTADO** para construir a chave
4. Busca protocolo nos JSONs com TEXTO 100% LITERAL
5. Exibe protocolo com ZERO modificações/alucinações
6. Gera PDF profissional (1 página)

═══════════════════════════════════════════════════════════════════════════════
⚠️ REGRA OURO - NÃO QUEBRAR ISSO
═══════════════════════════════════════════════════════════════════════════════

TEXTO 100% LITERAL significa:
✅ CORRETO: Copiar EXATAMENTE do JSON, palavra por palavra
❌ ERRADO: Resumir, parafrasear, interpretar, adicionar contexto

SE A CHAVE NÃO EXISTIR:
- Mostrar: "⚠️ Protocolo não encontrado para a chave: [chave]"
- NÃO INVENTAR nada!

═══════════════════════════════════════════════════════════════════════════════
🎬 FLUXO DO APP (5 TELAS) - LADO É FUNDAMENTAL!
═══════════════════════════════════════════════════════════════════════════════

TELA 1: WELCOME
├─ Logo IA BEAUTY
├─ Campo "Qual é o seu nome?"
└─ Botão "Começar"

TELA 2: CAMERA ⭐ (DETECTA O LADO - RESULTADO CRUCIAL!)
├─ Instrução: "Tire uma foto frontal com cabelos presos"
├─ Ativa câmera web
├─ Detecta landmarks (68 pontos faciais)
├─ Desenha LINHA IMAGINÁRIA HORIZONTAL no ápice das sobrancelhas
├─ **COMPARA E DETERMINA:**
│  ├─ Se esquerda está ACIMA → userData.side = 'esquerdo_alto' ⭐
│  └─ Se direita está ACIMA → userData.side = 'direito_alto' ⭐
├─ Mostra indicador visual
├─ Captura foto: userData.photo
└─ Botão "Tirar Foto"

⭐ ESTE RESULTADO (userData.side) SERÁ USADO NA CHAVE! ⭐

TELA 3: QUIZ (4 Perguntas)
P1: Seu rosto é LARGO ou LONGO? → userData.p1
P2: A assimetria te INCOMODA? → userData.p2
P3: Gosta de linhas RETAS, CURVAS ou DIAGONAIS? → userData.p3
P4: Você GOSTA deste padrão? → userData.p4

⭐ userData.side JÁ VEM DA CÂMERA (não pergunta aqui!) ⭐

TELA 4: LOADING
├─ "Construindo chave..."
├─ "Buscando protocolo..."
└─ Spinner

**CONSTRUÇÃO DA CHAVE (USANDO O LADO DETECTADO):**
const chave = `${userData.p1}_${userData.p2}_${userData.p3}_${userData.p4}_${userData.side}`

EXEMPLO:
userData.p1 = 'largo'
userData.p2 = 'incomoda'
userData.p3 = 'retas'
userData.p4 = 'gosta'
userData.side = 'esquerdo_alto' ← VEIO DA CÂMERA!

CHAVE FINAL: largo_incomoda_retas_gosta_esquerdo_alto

TELA 5: PROTOCOLO FINAL
├─ Foto (capturada pela câmera)
├─ Nome da pessoa
├─ "Lado detectado: ESQUERDO MAIS ALTO" ou "Lado detectado: DIREITO MAIS ALTO"
├─ ANÁLISE DE ROSTO (4 campos com TEXTO 100% LITERAL):
│  ├─ Cabelo: [TEXTO EXATO DO JSON]
│  ├─ Gola: [TEXTO EXATO DO JSON]
│  ├─ Franja: [TEXTO EXATO DO JSON]
│  └─ Nariz: [TEXTO EXATO DO JSON]
├─ ANÁLISE DE CORPO (3 comprimentos com TEXTO 100% LITERAL):
│  ├─ Curto: Estrutura | Textura
│  ├─ Médio: Estrutura | Textura
│  └─ Longo: Estrutura | Textura
└─ Botões: "📥 Baixar PDF" | "🔄 Recomeçar"

═══════════════════════════════════════════════════════════════════════════════
🔍 LÓGICA DA CÂMERA (RESULTADO VAI PARA A CHAVE!)
═══════════════════════════════════════════════════════════════════════════════

IMPLEMENTAÇÃO:
1. Detectar landmarks[17] = Ápice sobrancelha ESQUERDA
2. Detectar landmarks[26] = Ápice sobrancelha DIREITA
3. Comparar Y-coordinates:
   
   if (landmarks[17].y < landmarks[26].y) {
     userData.side = 'esquerdo_alto'
   } else {
     userData.side = 'direito_alto'
   }

4. Desenhar linha visual
5. Capturar foto: userData.photo
6. ⭐ userData.side SERÁ USADO NA CHAVE DEPOIS! ⭐

═══════════════════════════════════════════════════════════════════════════════
📊 FLUXO DA CHAVE (LADO É ESSENCIAL!)
═══════════════════════════════════════════════════════════════════════════════

Passo 1: CÂMERA roda
  userData.side = 'esquerdo_alto' OU 'direito_alto'

Passo 2: QUIZ coleta 4 respostas
  userData.p1, userData.p2, userData.p3, userData.p4

Passo 3: CONSTRUIR CHAVE (usando TUDO, incluindo lado!)
  chave = `${p1}_${p2}_${p3}_${p4}_${lado}`
  
  EXEMPLO: largo_incomoda_retas_gosta_esquerdo_alto

Passo 4: BUSCAR no JSON
  protocol = protocolos.protocolos['largo_incomoda_retas_gosta_esquerdo_alto']

Passo 5: EXIBIR protocolo com TEXTO 100% LITERAL

═══════════════════════════════════════════════════════════════════════════════
💾 JSONs (42 chaves × 2 lados = 84 combinações!)
═══════════════════════════════════════════════════════════════════════════════

PROTOCOLOS.JSON:
{
  "protocolos": {
    "largo_incomoda_retas_gosta_esquerdo_alto": { ... },
    "largo_incomoda_retas_gosta_direito_alto": { ... },
    ... (84 chaves totais)
  }
}

CORPO.JSON (não varia por lado):
{
  "ampulheta": {
    "curto": { "estrutura": "[TEXTO]", "textura": "[TEXTO]" },
    "medio": { "estrutura": "[TEXTO]", "textura": "[TEXTO]" },
    "longo": { "estrutura": "[TEXTO]", "textura": "[TEXTO]" }
  }
}

═══════════════════════════════════════════════════════════════════════════════
📄 PDF (Uma Página A4)
═══════════════════════════════════════════════════════════════════════════════

[HEADER]
- Logo + Nome + "Lado detectado: ESQUERDO MAIS ALTO"

[FOTO]
- Imagem da câmera

[ROSTO]
- Título: "PROTOCOLO DE ROSTO"
- Cabelo | Gola | Franja | Nariz (TEXTO 100% LITERAL)

[CORPO]
- Título: "PROTOCOLO DE CORPO"
- Curto | Médio | Longo (TEXTO 100% LITERAL)

═══════════════════════════════════════════════════════════════════════════════
🎨 CORES
═══════════════════════════════════════════════════════════════════════════════

primary: #8B5A8A
secondary: #D4A574
bg: #F5F3F0
accent: #2F2F2F

Fontes: Playfair Display + Poppins

═══════════════════════════════════════════════════════════════════════════════
✅ CHECKLIST FINAL
═══════════════════════════════════════════════════════════════════════════════

✓ Câmera detecta lado (userData.side)
✓ Lado SALVO e USADO na chave
✓ Chave construída: p1_p2_p3_p4_LADO ⭐
✓ JSON buscado com chave completa
✓ Texto exibido 100% LITERAL
✓ PDF mostra qual lado foi detectado
✓ Responsivo

═══════════════════════════════════════════════════════════════════════════════
⚡ TOP 5 PRIORIDADES
═══════════════════════════════════════════════════════════════════════════════

1. CÂMERA: Detecta lado + salva em userData.side ⭐
2. QUIZ: 4 respostas + lado vem da câmera
3. CHAVE: Construir com userData.side ⭐
4. BUSCA: JSON com chave completa
5. PDF: 1 página, lado detectado, TEXTO LITERAL

═══════════════════════════════════════════════════════════════════════════════

CRIAR AGORA! 🚀

O LADO DETECTADO PELA CÂMERA É FUNDAMENTAL!
