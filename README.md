# MapaVivo

**Um aplicativo mobile social de mapas com localização em tempo real e chat colaborativo.**

O MapaVivo começa como um mapa interativo (estilo Google Maps) e evolui para uma plataforma onde as pessoas podem compartilhar experiências, comentários e conversas em tempo real sobre lugares e trajetos.

---

## ✨ Funcionalidades (MVP)

- Mapa interativo com localização do usuário em tempo real
- Busca e visualização de pontos de interesse próximos
- Comentários e avaliações por local
- **Chat em tempo real** por lugar ou trajeto
- Localização em background (futuro)
- Interface moderna e fluida (Android + iOS)

### Próximas funcionalidades planejadas
- Precisão avançada de localização
- Trajetos colaborativos
- Presença de usuários ("quem está aqui agora")
- Modo offline
- Notificações push
- Fotos e mídia nos comentários

---

## 🛠️ Tecnologias Utilizadas

### Frontend Mobile
- **Expo** (SDK mais recente)
- **Expo Router** (Next.js style routing)
- **React Native**
- **NativeWind v4** (Tailwind CSS)
- **react-native-maps** + `expo-location`
- **Reanimated 3** + Gestures

### Backend & Banco de Dados
- **Supabase** (Postgres + PostGIS + Realtime)
- Autenticação Supabase Auth
- Realtime via WebSockets
- Edge Functions (Deno)

### Estado e Cache
- **TanStack Query**
- **Zustand**

### Build e Deploy
- **Expo Application Services (EAS)**

---

## 📁 Estrutura de Pastas

```bash
app/
├── (tabs)/          # Telas principais (Tabs)
│   ├── map.tsx
│   ├── explore.tsx
│   └── profile.tsx
├── place/[id]/      # Detalhe do lugar + chat
├── auth/            # Login, cadastro
├── _layout.tsx
├── api/             # Supabase queries
└── components/      # Componentes reutilizáveis

supabase/
├── migrations/      # SQL das tabelas
└── functions/       # Edge Functions
