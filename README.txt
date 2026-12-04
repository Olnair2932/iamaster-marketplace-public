IAMaster Marketplace - Site
Site: https://iamaster-1d82a.web.app

Este repo e so o site. Escuta Firestore e Realtime do projeto iamaster-1d82a, colecao agentes_craft.

1) Site - iamaster-marketplace-public
- index.html, firebase.json, workflow firebase-hosting.yml
- Deploy automatico no push para main
- Botao Baixar APK aponta para o repo de downloads

2) App Android - AgenteCraft-Android
- Pacote: com.aistudio.agentcraft.iamaster
- Projeto Firebase: iamaster-1d82a
- Cria, edita, conversa e publica agentes
- Build: GitHub Actions Gerar APK AgenteCraft
- Assinatura: keystore fixa agenteCraft-release.keystore (nao esta no repo)
- SHA-1 cadastrado no Firebase Console

3) Download publico (so APK) - iamaster-downloads
- Unico repo publico so para download, sem codigo-fonte
- Release atual: v1.2 - iamaster-v1.2.apk
- Link: https://github.com/Olnair2932/iamaster-downloads/releases/download/v1.2/iamaster-v1.2.apk
- Para atualizar: criar release vX.Y, depois atualizar APK_URL em index.html

Fluxo: App -> Login Google -> Criar agente -> Publicar -> Sincronizar Firestore -> Site mostra agente -> Botao Conversar -> Baixar APK v1.2

Seguranca:
- google-services.json nunca vai para o Git, vai via secret GOOGLE_SERVICES_JSON
- *.keystore nunca vai para o Git, vai via secret KEYSTORE_BASE64
- Nunca colar Service Account JSON, base64 da keystore ou chave Gemini no chat
