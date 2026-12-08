IAMaster Marketplace - Site
Site: https://iamaster-1d82a.web.app

Este repo e so o site. Escuta Firestore e Realtime do projeto iamaster-1d82a, colecao agentes_craft.

1) Site - iamaster-marketplace-public
- index.html, firebase.json, workflow firebase-hosting.yml
- Deploy automatico no push para main
- Botao Baixar APK aponta para o repo do app

2) App Android - AgenteCraft-Android
- Pacote: com.aistudio.agentcraft.iamaster
- Projeto Firebase: iamaster-1d82a
- Cria, edita, conversa e publica agentes
- Build: GitHub Actions Gerar APK AgenteCraft
- Assinatura: keystore fixa agenteCraft-release.keystore (nao esta no repo)
- SHA-1 cadastrado no Firebase Console

3) Download publico (APK) - AgenteCraft-Android
- Release atual: v1.5 - app-debug.apk
- Link: https://github.com/Olnair2932/AgenteCraft-Android/releases/download/v1.5/app-debug.apk
- Para atualizar: criar release vX.Y no AgenteCraft-Android, depois atualizar APK_URL em index.html

Fluxo: App -> Login Google -> Criar agente -> Publicar -> Sincronizar Firestore -> Site mostra agente -> Botao Conversar -> Baixar APK v1.5

Correcoes:
- v1.4 - Sync por PATCH em agentes_craft/{agent.id} + token Firebase Auth, sem duplicar, sem filtro isPreset
- v1.5 - Ao tocar em Conversar, abre a ultima conversa do agente em vez de criar nova toda vez. Conversa nao some ao fechar o app.
- Firestore limpo: 8 agentes (1,2,3,4,5,6,7,10), sem ID aleatorio, sem duplicado
- AMeta AI: Manual vivo da Meta AI dentro do AgenteCraft - tira duvidas sobre Meta AI e Llama, ensina integrar via Llama API ou Groq, da codigo Kotlin pronto, compara Llama vs Gemini e separa o que e oficial do que e terceiro. So usa informacoes publicas.

Seguranca:
- Firestore: allow read: if true; allow create/update/delete: if request.auth != null
- Realtime DB: agentes_craft read true, write auth != null; admins so admin
- google-services.json nunca vai para o Git, vai via secret GOOGLE_SERVICES_JSON
- *.keystore nunca vai para o Git, vai via secret KEYSTORE_BASE64
- Nunca colar Service Account JSON, base64 da keystore, chave Gemini ou chave Groq no chat
