# bfx-facs-scheduler

Scheduler facility for `bfx-svc-boot-js` workers. It schedules functions with [node-schedule](https://github.com/node-schedule/node-schedule) and tracks them by key. When the worker stops, the facility cancels future runs of the jobs it still tracks.

## Install

```sh
npm install @bitfinex/bfx-facs-scheduler
```

## Usage

Register the facility in the worker's `init()` and use it after the facilities have started. The sample shows only the parts of a worker class that use the facility:

```js
const WrkBase = require('@bitfinex/bfx-wrk-base')
const async = require('async')

class MyWorker extends WrkBase {
  init () {
    super.init()

    this.setInitFacs([
      ['fac', '@bitfinex/bfx-facs-scheduler', '0', '0', {}, 0]
    ])
  }

  _start (cb) {
    async.series([
      next => { super._start(next) },
      next => {
        // every 30 seconds
        this.scheduler_0.add('sync', () => { console.log('sync') }, '*/30 * * * * *')
        // every day at 03:00
        this.scheduler_0.add('cleanup', () => { console.log('cleanup') }, '0 3 * * *')
        next()
      }
    ], cb)
  }
}
```

The facility is available on the worker as `scheduler_<label>`, where the label is the fourth item of the `setInitFacs` entry. It has no options of its own and no config file.

## Methods

| Method | Description |
|---|---|
| `add(k, f, w)` | Schedules `f` under the key `k` with the node-schedule rule `w`. |
| `del(k)` | Cancels the job stored under `k`. An unknown key is ignored. |

`w` is anything `scheduleJob` of node-schedule accepts, for example a cron string with five fields or with six when the first one is seconds, a `Date` for a single run, a `RecurrenceRule` or a rule object such as `{ hour: 3, minute: 0 }`. Rules use the time zone of the process, which `bfx-svc-boot-js` sets to UTC, unless the rule has its own `tz`, as in `{ rule: '0 3 * * *', tz: 'Europe/Rome' }`. An invalid cron string or a `Date` in the past schedules nothing and raises no error.

`f` receives the scheduled date. Each run is scheduled independently, so async runs can overlap. `node-schedule` emits an `error` event on the job if `f` throws or rejects.

To replace a job, call `del(k)` before `add`.
