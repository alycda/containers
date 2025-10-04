# Health Check Helpers for @cloudflare/containers

## Overview

Once the `container.health` property is available in workerd (see [workerd PR](https://github.com/alycda/workerd/tree/feature/docker-healthcheck-support)), this package can provide helper methods to simplify working with container health checks.

## Proposed Additions

### 1. `waitUntilHealthy()` Method

Add a built-in method to wait for container health:

```typescript
export class Container extends DurableObject {
  /**
   * Wait for the container to become healthy.
   *
   * @param timeout - Maximum time to wait in milliseconds (default: 60000)
   * @param checkInterval - How often to check health in milliseconds (default: 1000)
   * @returns Promise that resolves when healthy
   * @throws Error if timeout is reached or container becomes unhealthy
   */
  async waitUntilHealthy(timeout: number = 60000, checkInterval: number = 1000): Promise<void> {
    const startTime = Date.now();

    while (true) {
      const health = this.container.health;

      // Container is healthy - success!
      if (health === 'healthy') {
        return;
      }

      // Container explicitly unhealthy - fail fast
      if (health === 'unhealthy') {
        throw new Error(`Container health check failed: unhealthy`);
      }

      // Check timeout
      if (Date.now() - startTime > timeout) {
        throw new Error(`Container failed to become healthy within ${timeout}ms. Current status: ${health}`);
      }

      // Wait before next check
      await new Promise(resolve => setTimeout(resolve, checkInterval));
    }
  }
}
```

### 2. Enhanced `startContainerIfNotRunning()`

Update existing method to optionally wait for health:

```typescript
/**
 * Start the container if not running, optionally waiting for health check.
 *
 * @param options.waitForHealth - If true, wait for container to be healthy (default: false)
 * @param options.healthTimeout - Max time to wait for health (default: 60000ms)
 */
async startContainerIfNotRunning(
  options?: {
    waitForHealth?: boolean;
    healthTimeout?: number;
  }
): Promise<void> {
  // Existing start logic...

  if (options?.waitForHealth) {
    await this.waitUntilHealthy(options.healthTimeout);
  }
}
```

### 3. Health Status Getter

Add a convenient property to check current health:

```typescript
export class Container extends DurableObject {
  /**
   * Get the current health status of the container.
   *
   * @returns Health status: 'none' | 'starting' | 'healthy' | 'unhealthy' | ''
   */
  get healthStatus(): string {
    return this.container.health || 'unknown';
  }

  /**
   * Check if the container is healthy and ready to handle requests.
   */
  get isHealthy(): boolean {
    return this.container.health === 'healthy';
  }
}
```

## Usage Examples

### Basic Example

```typescript
import { Container } from '@cloudflare/containers';

export class MyApp extends Container {
  defaultPort = 8080;
  sleepAfter = '10m';

  override async onStart(): Promise<void> {
    // Wait for container to be healthy before accepting requests
    await this.waitUntilHealthy();
    console.log('Container is healthy and ready!');
  }

  async fetch(request: Request): Promise<Response> {
    // Can check health status at any time
    if (!this.isHealthy) {
      return new Response('Service starting...', { status: 503 });
    }

    return this.containerFetch(request);
  }
}
```

### Advanced Example with Custom Timeout

```typescript
export class DatabaseContainer extends Container {
  defaultPort = 5432;

  override async onStart(): Promise<void> {
    try {
      // Database might take longer to start
      await this.waitUntilHealthy(120000, 2000); // 2min timeout, check every 2s
      console.log('Database ready for connections');
    } catch (error) {
      console.error('Database failed to start:', error);
      throw error;
    }
  }
}
```

### Using with Existing startContainerIfNotRunning

```typescript
export class WebApp extends Container {
  async fetch(request: Request): Promise<Response> {
    // Start container and wait for it to be healthy
    await this.startContainerIfNotRunning({
      waitForHealth: true,
      healthTimeout: 30000
    });

    return this.containerFetch(request);
  }
}
```

## Implementation Notes

### TypeScript Types

Update `src/types.ts` to include health property:

```typescript
interface Container {
  readonly running: boolean;
  readonly health: 'none' | 'starting' | 'healthy' | 'unhealthy' | '';

  start(options?: ContainerStartupOptions): void;
  monitor(): Promise<void>;
  destroy(error?: any): Promise<void>;
  signal(signo: number): void;
  getTcpPort(port: number): Fetcher;
}
```

### Backward Compatibility

- All new methods are **optional** - existing code continues to work
- `health` property returns empty string on older workerd versions
- Helper methods gracefully handle missing health status

### Testing

Test cases needed:
1. `waitUntilHealthy()` resolves when container becomes healthy
2. `waitUntilHealthy()` throws on timeout
3. `waitUntilHealthy()` throws when container becomes unhealthy
4. `isHealthy` returns correct boolean
5. Works with containers that don't have HEALTHCHECK (returns 'none')

## Dependencies

**Requires:**
- workerd with `container.health` property support
- Minimum workerd version: TBD (once PR is merged)

**Optional:**
- Docker image with HEALTHCHECK defined (recommended)

## Benefits

✅ **Simpler**: No need to write custom polling logic
✅ **Reliable**: Standard timeout and error handling
✅ **Flexible**: Configurable timeouts and intervals
✅ **Type-safe**: Full TypeScript support
✅ **Compatible**: Works with existing Container API

## Migration Guide

### Before (Manual Polling)

```typescript
async waitForReady() {
  for (let i = 0; i < 60; i++) {
    try {
      const timeout = new Promise((_, reject) =>
        setTimeout(() => reject(new Error('timeout')), 3000)
      );

      await Promise.race([
        this.container.getTcpPort(8080).fetch('http://localhost:8080/health'),
        timeout
      ]);

      return; // Success
    } catch (error) {
      // Retry...
    }
    await new Promise(resolve => setTimeout(resolve, 1000));
  }
  throw new Error('Failed to start');
}
```

### After (With Helpers)

```typescript
async waitForReady() {
  await this.waitUntilHealthy();
}
```

Much cleaner! 🎉

## Next Steps

1. ✅ Get workerd PR merged with `container.health` property
2. ⏳ Implement helper methods in this package
3. ⏳ Add comprehensive tests
4. ⏳ Update documentation and examples
5. ⏳ Release new version

---

**Related:**
- workerd PR: https://github.com/alycda/workerd/tree/feature/docker-healthcheck-support
- Docker HEALTHCHECK docs: https://docs.docker.com/reference/dockerfile/#healthcheck
