# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a PowerShell module project following standard PowerShell development practices. The module is structured with a manifest file (.psd1) and module file (.psm1) in the `src/` directory, Pester tests in `tests/`, and example scripts in `scripts/`.

## Development Commands

### Module Development
```powershell
# Import the module for testing/development
Import-Module .\src\PowerShellProject.psd1 -Force

# Reload module after changes (force reimport)
Remove-Module PowerShellProject -ErrorAction SilentlyContinue
Import-Module .\src\PowerShellProject.psd1 -Force
```

### Testing
```powershell
# Install Pester if needed (run as admin or with -Scope CurrentUser)
Install-Module -Name Pester -Force -SkipPublisherCheck

# Run all tests
Invoke-Pester .\tests\

# Run tests with detailed output
Invoke-Pester .\tests\ -Output Detailed

# Run a specific test file
Invoke-Pester .\tests\PowerShellProject.Tests.ps1

# Run tests with code coverage
Invoke-Pester .\tests\ -CodeCoverage .\src\*.ps1,.\src\*.psm1
```

### Module Validation
```powershell
# Test module manifest validity
Test-ModuleManifest .\src\PowerShellProject.psd1

# Get module information
Get-Module PowerShellProject -ListAvailable
```

## Architecture and Structure

### Core Module Files
- **src/PowerShellProject.psd1**: Module manifest containing metadata, version, exported functions, and PowerShell version requirements
- **src/PowerShellProject.psm1**: Main module file containing function implementations and module initialization

### Key Architecture Patterns
- **Function Export**: Functions must be explicitly added to the `FunctionsToExport` array in the manifest and the `Export-ModuleMember` call in the .psm1 file
- **Module Loading**: The .psm1 file is the RootModule specified in the manifest, which PowerShell loads automatically
- **Versioning**: Module version is maintained in the manifest file and referenced in the module file

### Adding New Functions
When adding new functions to this module:
1. Define the function in `src/PowerShellProject.psm1`
2. Add the function name to the `FunctionsToExport` array in `src/PowerShellProject.psd1`
3. Add the function name to the `Export-ModuleMember -Function` array in the .psm1 file
4. Create corresponding Pester tests in `tests/PowerShellProject.Tests.ps1`

### Testing Strategy
- Tests use Pester framework with BeforeAll/AfterAll blocks for module import/cleanup
- Module is imported with `-Force` to ensure fresh state during testing
- Tests validate both module loading and functionality
- Module is removed after tests to prevent conflicts

### PowerShell Compatibility
- Target PowerShell version: 5.1 and later (specified in manifest)
- Cross-platform compatible (PowerShell Core support)
- Uses standard PowerShell conventions and best practices

## Development Workflow

1. Make changes to functions in `src/PowerShellProject.psm1`
2. Update `FunctionsToExport` and `Export-ModuleMember` if adding new functions
3. Write/update tests in `tests/PowerShellProject.Tests.ps1`
4. Test the module: `Invoke-Pester .\tests\`
5. Validate manifest: `Test-ModuleManifest .\src\PowerShellProject.psd1`
6. Update module version in manifest if needed