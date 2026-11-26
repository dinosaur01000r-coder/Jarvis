name: Build APK
on:
   push:
   workflow_dispatch:
jobs:
   runs-on: ubuntu-latest
      - uses: actions/checkout@v4
      - run: unzip -q jarvis-github-v2.zip
      - uses: actions/setup-jarv@v4
        with:
          gradle-version; 8.7
       - run:  gradle assembledebug --no-daemon
        working-directory; jarvis2
       - uses: actions/upload-artifact@v4
         with:
           name: jarvis-APk
           path: jarvis/app/build/outputs/apl/debug/app-debug.app
