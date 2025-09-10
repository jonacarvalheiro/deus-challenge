# Selenium Debug Guide

## 🐛 Debugging Options

### Option 1: Chrome DevTools Debugger (Recommended)

1. **Start the debug session:**
   ```bash
   npm run selenium:debug
   ```

2. **Open Chrome DevTools:**
   - Open Chrome browser
   - Go to `chrome://inspect`
   - Click "Open dedicated DevTools for Node"
   - The debugger will pause at the first `debugger;` statement

3. **Debug with breakpoints:**
   - Set breakpoints in the DevTools Sources tab
   - Use Step Over (F10), Step Into (F11), Step Out (Shift+F11)
   - Inspect variables in the Scope panel
   - Use the Console to evaluate expressions

### Option 2: VS Code Debugger

1. **Create launch configuration** (`.vscode/launch.json`):
   ```json
   {
     "version": "0.2.0",
     "configurations": [
       {
         "type": "node",
         "request": "launch",
         "name": "Debug Selenium Test",
         "program": "${workspaceFolder}/selenium/test-pom.js",
         "console": "integratedTerminal",
         "skipFiles": ["<node_internals>/**"]
       }
     ]
   }
   ```

2. **Set breakpoints:**
   - Click in the gutter next to line numbers
   - Or use `debugger;` statements (already added)

3. **Start debugging:**
   - Press F5 or click the Debug button
   - Use the debug toolbar to step through code

### Option 3: Command Line Debugging

1. **Start with breakpoint:**
   ```bash
   npm run selenium:debug
   ```
   - This will pause at the first `debugger;` statement

2. **Start without initial breakpoint:**
   ```bash
   npm run selenium:debug-chrome
   ```
   - This starts the debugger but doesn't pause initially

## 🔍 Debugging Tips

### Current Debugger Statements Added:
- **Breakpoint 1**: Before navigation to booking.com
- **Breakpoint 2**: Before performing search
- **Breakpoint 3**: Before verifying results
- **Breakpoint 4**: On error (catch block)
- **Search breakpoints**: After each step in the search process

### What to Look For:
1. **Element selectors**: Check if they match the current DOM
2. **Timing issues**: Look for elements not being ready
3. **Stale element references**: Elements becoming invalid
4. **Page load issues**: Check if pages are loading completely

### Common Issues to Debug:
1. **Destination input not found**: Check if `input[name="ss"]` exists
2. **Autocomplete not appearing**: Check if the selector is correct
3. **Date picker not opening**: Check if the button selector is correct
4. **Search not working**: Check if the search button selector is correct

## 🛠️ Quick Fixes to Try

1. **Update selectors** in the page objects based on current DOM
2. **Add more waits** for dynamic content
3. **Check for cookie popups** that might block interactions
4. **Verify Chrome version** compatibility

## 📝 Debugging Workflow

1. Start with `npm run selenium:debug`
2. Set breakpoints at key points
3. Step through the code line by line
4. Inspect the browser state at each breakpoint
5. Update selectors as needed
6. Test the fixes

The debugger will help you see exactly where the test fails and what the current DOM structure looks like!
