```json5
{
    version: "1.0.0", 

    configurations: [
      {
          name: "My Launch", // Launch name
          program: "${workspace_folder}/my_executable",
          cwd: "${workspace_folder}",
          depends: ["My Task"], // Execute task "My Task" before "My Launch"
          default: true|false,  // Default launch configuration
          hidden: true|false,   // Hide configuration from list

          // DAP Configuration (optional)
          type: "cppdpg", // Equals to 'dap.adapters.[key]' from your DAP config

          // Extra fields are forwarded to dap.run() command
      }
    ]
}
```