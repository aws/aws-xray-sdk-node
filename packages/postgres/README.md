
## Requirements

* AWS X-Ray SDK Core
* Postgres 6.1.0 or greater

## AWS X-Ray and Postgres

The AWS X-Ray Postgres package automatically records query information and request
and response data. Simply patch the Postgres package via `capturePostgres` as shown below.

The AWS X-Ray SDK Core has two modes - `manual` and `automatic`.
Automatic mode uses the `cls-hooked` package and automatically
tracks the current segment and subsegment. This is the default mode.
Manual mode requires that you pass around the segment reference. See the examples below.

### Environment variables

    POSTGRES_DATABASE_VERSION        Sets additional data for the sql subsegment.
    POSTGRES_DRIVER_VERSION          Sets additional data for the sql subsegment.

### Lambda example

Use ES modules (`.mjs` or `"type": "module"`) for the JavaScript examples.
Patch the driver before creating clients. In Lambda, create the pool outside
the handler so warm invocations can reuse connections.

```js
import AWSXRay from 'aws-xray-sdk';
import pg from 'pg';

const { Pool } = AWSXRay.capturePostgres(pg);
const pool = new Pool();

export const handler = async () => {
  const { rows } = await pool.query('SELECT $1::text AS name', ['Ada']);
  return rows[0];
};
```

### Automatic mode

Call this function within an active X-Ray segment, for example in a traced
request handler. The patcher gets the parent segment from the current context.

```js
import capturePostgres from 'aws-xray-sdk-postgres';
import pg from 'pg';

const { Client } = capturePostgres(pg);

export async function getName(name) {
  const client = new Client();
  await client.connect();
  try {
    const { rows } = await client.query('SELECT $1::text AS name', [name]);
    return rows[0].name;
  } finally {
    await client.end();
  }
}
```

### Manual mode

Enable manual mode once at startup. Pass the parent segment after the
callback. The caller owns the segment and closes it when the work is done.

```js
import AWSXRay from 'aws-xray-sdk-core';
import capturePostgres from 'aws-xray-sdk-postgres';
import pg from 'pg';

AWSXRay.enableManualMode();
const { Pool } = capturePostgres(pg);
const pool = new Pool();

export async function getName(name, segment) {
  const client = await pool.connect();
  try {
    return await new Promise((resolve, reject) => {
      client.query('SELECT $1::text AS name', [name], (err, result) => {
        if (err) return reject(err);
        resolve(result.rows[0].name);
      }, segment);
    });
  } finally {
    client.release();
  }
}
```

### TypeScript

With `esModuleInterop` enabled, use the top-level SDK's typed
`capturePostgres` export. This example uses automatic mode.

```ts
import AWSXRay from 'aws-xray-sdk';
import pg from 'pg';

const { Pool } = AWSXRay.capturePostgres(pg);
const pool = new Pool();

export async function getName(name: string): Promise<string> {
  const { rows } = await pool.query<{ name: string }>(
    'SELECT $1::text AS name',
    [name],
  );
  return rows[0].name;
}
```
