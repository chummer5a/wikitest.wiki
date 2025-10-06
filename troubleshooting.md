# Troubleshooting Guide

This guide helps you resolve common issues with Chummer5a.

## Installation Issues

### Application Won't Start

**Symptoms**: Double-clicking Chummer5a.exe does nothing or shows an error.

**Solutions**:

1.  **Check .NET Framework**: Ensure you have .NET Framework 4.8 or later installed
    *   Download from Microsoft's website if needed
2.  **Run as Administrator**: Right-click Chummer5a.exe and select "Run as administrator"
3.  **Check Antivirus**: Temporarily disable antivirus software
4.  **Windows Compatibility**: Try running in Windows compatibility mode

### Data Files Won't Download

**Symptoms**: Application starts but can't download character data files.

**Solutions**:

1.  **Check Internet Connection**: Ensure you have a stable internet connection
2.  **Firewall Settings**: Allow Chummer5a through Windows Firewall
3.  **Proxy Settings**: Configure proxy settings if using a corporate network
4.  **Manual Download**: Download data files manually from the GitHub repository

## Performance Issues

### Slow Loading Times

**Symptoms**: Application takes a long time to start or load characters.

**Solutions**:

1.  **Close Other Applications**: Free up system resources
2.  **Check Available RAM**: Ensure you have at least 4GB of available RAM
3.  **Clear Cache**: Delete the cache folder in Chummer5a's directory
4.  **Update Graphics Drivers**: Ensure your graphics drivers are up to date

### Character Sheet Rendering Issues

**Symptoms**: Character sheets don't display properly or are slow to render.

**Solutions**:

1.  **Update Graphics Drivers**: Install the latest drivers for your graphics card
2.  **Disable Hardware Acceleration**: Try disabling hardware acceleration in Chummer5a settings
3.  **Reduce Sheet Complexity**: Simplify character sheets with fewer elements

## Character Creation Issues

### Validation Errors

**Symptoms**: Character shows red validation errors that prevent saving.

**Common Solutions**:

1.  **Check Attribute Totals**: Ensure attributes don't exceed racial maximums
2.  **Verify Skill Points**: Don't exceed available skill points
3.  **Review Qualities**: Ensure positive and negative qualities are balanced
4.  **Check Equipment**: Verify you have enough resources for purchased equipment

### Missing Data Files

**Symptoms**: Certain options or equipment don't appear in character creation.

**Solutions**:

1.  **Update Data Files**: Download the latest data files from the repository
2.  **Check File Integrity**: Verify all data files are present and not corrupted
3.  **Reinstall**: Completely uninstall and reinstall Chummer5a

## File Management Issues

### Can't Save Characters

**Symptoms**: Unable to save character files or save operations fail.

**Solutions**:

1.  **Check File Permissions**: Ensure you have write permissions to the save directory
2.  **Disk Space**: Verify you have sufficient free disk space
3.  **File Path Length**: Avoid extremely long file paths
4.  **Antivirus Interference**: Temporarily disable antivirus software

### Corrupted Character Files

**Symptoms**: Character files won't open or show corrupted data.

**Solutions**:

1.  **Backup Files**: Always keep backups of important characters
2.  **File Recovery**: Try opening backup versions of the character
3.  **Data Validation**: Use Chummer5a's built-in file validation tools
4.  **Manual Repair**: Edit the character file in a text editor (advanced users only)

## Network and Update Issues

### Can't Check for Updates

**Symptoms**: Application can't connect to update servers.

**Solutions**:

1.  **Internet Connection**: Verify your internet connection is working
2.  **Firewall Settings**: Allow Chummer5a through Windows Firewall
3.  **Proxy Configuration**: Configure proxy settings if needed
4.  **Manual Updates**: Download updates manually from GitHub

### Data File Sync Issues

**Symptoms**: Data files are out of date or inconsistent.

**Solutions**:

1.  **Force Update**: Use the "Force Update" option in Chummer5a settings
2.  **Clear Cache**: Delete the cache folder and restart the application
3.  **Manual Download**: Download data files manually from the repository
4.  **Reinstall**: Perform a clean reinstall of the application

## Advanced Troubleshooting

### Debug Mode

Enable debug mode for detailed error information:

1.  Create a shortcut to Chummer5a.exe
2.  Add `--debug` to the command line arguments
3.  Run the application and check the debug output

### Log Files

Check log files for detailed error information:

*   **Location**: Usually in `%APPDATA%\Chummer5a\Logs\`
*   **Format**: Text files with timestamps and error details
*   **Usage**: Send log files to developers when reporting issues

### System Requirements

Ensure your system meets the minimum requirements:

*   **OS**: Windows 10 or later
*   **RAM**: 4GB minimum, 8GB recommended
*   **Storage**: 2GB free space
*   **.NET Framework**: Version 4.8 or later
*   **Graphics**: DirectX 9 compatible

## Getting Additional Help

If these solutions don't resolve your issue:

1.  **Check GitHub Issues**: Search existing issues on the [GitHub repository](https://github.com/chummer5a/chummer5a/issues)
2.  **Create New Issue**: Provide detailed information about your problem
3.  **Community Forums**: Ask for help in community discussions
4.  **Developer Contact**: Reach out to the development team directly

### When Reporting Issues

Include the following information:

*   **Operating System**: Windows version and build
*   **Chummer5a Version**: Version number from the About dialog
*   **Error Messages**: Exact text of any error messages
*   **Steps to Reproduce**: Detailed steps that lead to the problem
*   **Log Files**: Relevant log file contents
*   **System Specifications**: RAM, processor, graphics card
