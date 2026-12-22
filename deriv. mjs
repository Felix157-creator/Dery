const APP_ID = '35iZYtrWazMJ8fBcpHsJj';
const REDIRECT = 'https://derivz.netlify.app/';

const reply = (body, status = 200, cookie) => new Response(JSON.stringify(body), {
  status,
  headers: { 'content-type': 'application/json', 'cache-control': 'no-store', ...(cookie && { 'set-cookie': cookie }) }
});
const session = (value, age) => `dt=${value}; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=${age}`;

export default async (req) => {
  const route = new URL(req.url).pathname.split('/').pop();

  if (route === 'token' && req.method === 'POST') {
    const { code, verifier } = await req.json().catch(() => ({}));
    if (!code || !verifier) return reply({ error: 'Missing login code' }, 400);
    const r = await fetch('https://auth.deriv.com/oauth2/token', {
      method: 'POST',
      headers: { 'content-type': 'application/x-www-form-urlencoded' },
      body: new URLSearchParams({ grant_type: 'authorization_code', client_id: APP_ID, code, code_verifier: verifier, redirect_uri: REDIRECT })
    });
    const t = await r.json().catch(() => ({}));
    if (!t.access_token) return reply({ error: 'Deriv did not accept the login' }, 401);
    return reply({ ok: true }, 200, session(t.access_token, t.expires_in || 3600));
  }

  if (route === 'logout' && req.method === 'POST') return reply({ ok: true }, 200, session('', 0));

  if (route === 'accounts') {
    const token = /(?:^|;\s*)dt=([^;]+)/.exec(req.headers.get('cookie') || '')?.[1];
    if (!token) return reply({ error: 'Not logged in' }, 401);
    const r = await fetch('https://api.derivws.com/trading/v1/options/accounts', {
      headers: { Authorization: `Bearer ${token}`, 'Deriv-App-ID': APP_ID }
    });
    return reply(await r.json().catch(() => ({})), r.status);
  }

  return reply({ error: 'Not found' }, 404);
};

export const config = { path: '/api/*' };
