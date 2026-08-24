# Site

Source of truth for the Extension Foundry business site (index + ChatBroom
privacy policy).

**Deploying**: GitHub Pages can't serve this private repo, so the live site
is the public mirror repo `rdurb/extension-foundry-site` (Pages from its
main branch), at https://rdurb.github.io/extension-foundry-site/.

The `Sync site` workflow pushes `site/` there automatically on every merge
to main that touches it. It needs a `SITE_SYNC_TOKEN` repo secret: a
fine-grained PAT (github.com/settings/personal-access-tokens → new) scoped
to only `rdurb/extension-foundry-site` with Contents read/write, saved via

    gh secret set SITE_SYNC_TOKEN --repo rdurb/extension-foundry

Store listings link to the live privacy policy — keep this synced.
