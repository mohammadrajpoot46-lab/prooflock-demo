# ProofLock — Resell Demo Kit

Lock client deliverables until payment is confirmed.

## Live Demo
https://mohammadrajpoot46-lab.github.io/prooflock-demo/

- Current deployment runs in **Resell Demo Mode** (no real Supabase keys or third-party branding).
- Enter a deliverable name and click **Create Lock Link** to preview a sample lock status and unlock code.

## Production Setup (For Buyers)
1. Create a [Supabase](https://supabase.com) project and add your project URL and `anon` key to your production build.
2. Create the `proofs` table and private `proofs` storage bucket with Row Level Security (RLS) policies.
3. Deploy the `get-signed-download` Edge Function to issue time-limited download links after verification.
4. Never commit `service_role` or secret keys to public client files.
