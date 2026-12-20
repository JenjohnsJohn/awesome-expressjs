# awesome-expressjs

Curated Express packages, selection notes and a practical evaluation exercise.

**Developer preview · MIT**

## Selection guide

| Dependency | Use case | Installation starting point |
|---|---|---|
| [helmet](https://www.npmjs.com/package/helmet) | Set response headers | `npm install helmet` |
| [cors](https://www.npmjs.com/package/cors) | Configure browser origins | `npm install cors` |
| [express-rate-limit](https://www.npmjs.com/package/express-rate-limit) | Limit request bursts | `npm install express-rate-limit` |
| [supertest](https://www.npmjs.com/package/supertest) | Test routes without a fixed port | `npm install supertest` |
| [multer](https://www.npmjs.com/package/multer) | Parse multipart uploads | `npm install multer` |
| [pino-http](https://www.npmjs.com/package/pino-http) | Attach request logging | `npm install pino-http` |

## Evaluation exercise

Exercise a small file and an oversized upload with Supertest. Check that the rejected file leaves no temporary copy and logs contain no file body.

The [machine-readable list](packages.json) is a shortlist. Check the upstream release, license, platform support and setup steps before adopting. Replace version markers with a compatible release. The offline check validates structure only.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
