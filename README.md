# prisma-27943

- Run `yarn` to install dependencies
- Run `npx prisma generate` to generate the Prisma client (should not create any changes)
- Run `npx tsoa routes` to generate the routes and see the error
- Apply the git patch with `git apply patch.diff`
- Run `npx tsoa routes` again to see that the error is resolved
