-- FIND YOURSELF starter schema. Run in Supabase SQL Editor.
create extension if not exists pgcrypto;

create table if not exists public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  display_name text not null check (char_length(display_name) between 2 and 40),
  bio text not null default '' check (char_length(bio) <= 240),
  interests text[] not null default '{}',
  is_public boolean not null default true,
  created_at timestamptz not null default now()
);

create table if not exists public.posts (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references public.profiles(id) on delete cascade,
  body text not null check (char_length(body) between 5 and 2000),
  status text not null default 'published' check (status in ('published','hidden')),
  created_at timestamptz not null default now()
);

create table if not exists public.likes (
  post_id uuid not null references public.posts(id) on delete cascade,
  user_id uuid not null references public.profiles(id) on delete cascade,
  created_at timestamptz not null default now(),
  primary key(post_id,user_id)
);

create table if not exists public.reports (
  id uuid primary key default gen_random_uuid(),
  post_id uuid not null references public.posts(id) on delete cascade,
  reporter_id uuid not null references public.profiles(id) on delete cascade,
  reason text not null default 'Community report',
  created_at timestamptz not null default now(),
  unique(post_id, reporter_id)
);

alter table public.profiles enable row level security;
alter table public.posts enable row level security;
alter table public.likes enable row level security;
alter table public.reports enable row level security;

create policy "Public profiles are viewable" on public.profiles
for select using (is_public = true or auth.uid() = id);
create policy "Members create own profile" on public.profiles
for insert with check (auth.uid() = id);
create policy "Members update own profile" on public.profiles
for update using (auth.uid() = id) with check (auth.uid() = id);
create policy "Members delete own profile" on public.profiles
for delete using (auth.uid() = id);

create policy "Published posts are viewable" on public.posts
for select using (status = 'published' or auth.uid() = user_id);
create policy "Members create own posts" on public.posts
for insert with check (auth.uid() = user_id);
create policy "Members update own posts" on public.posts
for update using (auth.uid() = user_id) with check (auth.uid() = user_id);
create policy "Members delete own posts" on public.posts
for delete using (auth.uid() = user_id);

create policy "Likes are visible to signed-in members" on public.likes
for select to authenticated using (true);
create policy "Members like as themselves" on public.likes
for insert to authenticated with check (auth.uid() = user_id);
create policy "Members remove own likes" on public.likes
for delete to authenticated using (auth.uid() = user_id);

create policy "Members submit reports" on public.reports
for insert to authenticated with check (auth.uid() = reporter_id);
create policy "Members see own reports" on public.reports
for select to authenticated using (auth.uid() = reporter_id);

-- Create a profile row after signup. The app can then update its public fields.
create or replace function public.handle_new_user()
returns trigger language plpgsql security definer set search_path = '' as $$
begin
  insert into public.profiles (id, display_name)
  values (new.id, coalesce(nullif(new.raw_user_meta_data ->> 'display_name',''), 'New member'));
  return new;
end;
$$;
drop trigger if exists on_auth_user_created on auth.users;
create trigger on_auth_user_created after insert on auth.users
for each row execute procedure public.handle_new_user();

-- IMPORTANT: Reports are private to their reporter. Moderation review requires a trusted
-- admin workflow (service role kept server-side only); never put service-role keys in the browser.
