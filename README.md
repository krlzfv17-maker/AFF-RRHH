# AFA Tractores Perú · Sistema de RR.HH. (Etapa 2)
Requisitos: Node.js 18+ y haber ejecutado `etapa2_base_de_datos.sql` en Supabase.
Local: `npm install` y `npm run dev` (http://localhost:5173).
Publicar (Vercel o Netlify): subir esta carpeta a un repositorio de GitHub, importarlo y definir las variables
`VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY` (están en `.env`). Comando de build: `npm run build`; carpeta de salida: `dist`.
En Supabase > Authentication > URL Configuration, agregar la dirección publicada como Site URL.
La clave publishable es pública por diseño; la seguridad la dan las políticas RLS del script SQL. Nunca use la clave service_role aquí.
