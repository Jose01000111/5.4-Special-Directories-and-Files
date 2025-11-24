# 5.4 🛠️ Special Directories and Files (weight: 1)

**Weight:** 1  
**Description:** Understanding and using special directories, temporary files, symbolic links, and sticky bit in Linux.

---

## Key Knowledge Areas & Notes

### 📂 Using Temporary Files and Directories
- **/tmp/**: Temporary files stored here are usually deleted on system reboot.  
- **/var/tmp/**: Temporary files stored here persist across reboots.  
- **Sticky bit**: Ensures that only the file owner can delete files in a shared directory.  
  - Example: `chmod +t /tmp/shared`  
  - Displayed as `t` at the end of permissions in `ls -l`.

### 🔗 Symbolic Links
- **ln -s**: Create symbolic (soft) links pointing to a file or directory.  
  - Example: `ln -s /home/alice/file.txt link.txt` → `link.txt` points to `file.txt`  
- Symbolic links can cross filesystems and reference directories.  
- **ls -d**: List directories themselves, not their contents. Useful with symbolic links:  
  - `ls -ld /path/to/link` shows the link target and permissions.

### 📄 Partial List of Files, Terms, and Utilities
- **/tmp/** → volatile temporary files  
- **/var/tmp/** → persistent temporary files  
- **Sticky bit** → restrict deletion in shared directories  
- **ls -d** → list directories themselves  
- **ln -s** → create symbolic links

### 💡 Exam Tips
- Always distinguish between `/tmp/` and `/var/tmp/`.  
- Sticky bit is important in directories shared by multiple users.  
- Use `ls -ld` to inspect directories and symbolic links.  
- Symbolic links vs hard links: symbolic links can point to directories and cross filesystems; hard links cannot.
