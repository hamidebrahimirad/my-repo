#!/usr/bin/env python3
"""
pack_and_hash.py

Usage:
    python pack_and_hash.py /path/to/folder -o output-name.zip
    python pack_and_hash.py . --output project-package.zip --metadata meta.json --include-hidden

What it does:
 - Creates a ZIP archive of the given folder (preserves directory structure).
 - Computes SHA-256 of the produced ZIP.
 - Writes a metadata JSON that includes filename, size, sha256, timestamp and included file count.
"""

import argparse
import hashlib
import json
import os
import sys
import time
from zipfile import ZipFile, ZIP_DEFLATED

def parse_args():
    p = argparse.ArgumentParser(description="Zip a folder, compute SHA-256 and write metadata.")
    p.add_argument("folder", help="Folder to pack")
    p.add_argument("-o", "--output", help="Output zip filename (default: <foldername>.zip)")
    p.add_argument("-m", "--metadata", help="Metadata JSON filename to write (default: <zipname>.meta.json)")
    p.add_argument("--include-hidden", action="store_true", help="Include hidden files (names starting with .)")
    p.add_argument("--follow-symlinks", action="store_true", help="Follow symlinks when adding files")
    return p.parse_args()

def make_zip(folder_path, zip_path, include_hidden=False, follow_symlinks=False):
    folder_path = os.path.abspath(folder_path)
    files_added = 0
    with ZipFile(zip_path, "w", compression=ZIP_DEFLATED, allowZip64=True) as zf:
        for root, dirs, files in os.walk(folder_path, followlinks=follow_symlinks):
            # optionally filter out hidden dirs
            if not include_hidden:
                dirs[:] = [d for d in dirs if not d.startswith(".")]
                files = [f for f in files if not f.startswith(".")]
            for fname in files:
                full = os.path.join(root, fname)
                # store relative path inside zip
                rel = os.path.relpath(full, start=os.path.dirname(folder_path))
                zf.write(full, arcname=rel)
                files_added += 1
    return files_added

def sha256_of_file(path, chunk_size=8192):
    h = hashlib.sha256()
    with open(path, "rb") as f:
        while True:
            chunk = f.read(chunk_size)
            if not chunk:
                break
            h.update(chunk)
    return h.hexdigest()

def human_size(n):
    # returns human readable size
    for unit in ["B","KB","MB","GB","TB"]:
        if n < 1024.0:
            return f"{n:3.1f}{unit}"
        n /= 1024.0
    return f"{n:.1f}PB"

def main():
    args = parse_args()
    folder = args.folder
    if not os.path.exists(folder):
        print(f"Error: folder '{folder}' does not exist.", file=sys.stderr)
        sys.exit(2)
    if os.path.isfile(folder):
        print(f"Error: '{folder}' is a file — expected a directory.", file=sys.stderr)
        sys.exit(2)

    default_zip = os.path.basename(os.path.abspath(folder.rstrip(os.sep))) + ".zip"
    zip_name = args.output or default_zip
    meta_name = args.metadata or (zip_name + ".meta.json")

    print(f"Packing folder: {folder}")
    print(f"Output zip: {zip_name}")
    print("This may take a while for large folders...")

    start = time.time()
    files_count = make_zip(folder, zip_name, include_hidden=args.include_hidden, follow_symlinks=args.follow_symlinks)
    elapsed = time.time() - start

    size_bytes = os.path.getsize(zip_name)
    sha = sha256_of_file(zip_name)

    metadata = {
        "source_folder": os.path.abspath(folder),
        "zip_file": os.path.abspath(zip_name),
        "zip_size_bytes": size_bytes,
        "zip_size_human": human_size(size_bytes),
        "sha256": sha,
        "files_added": files_count,
        "created_at_unix": int(start),
        "created_at_iso": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime(start)),
        "elapsed_seconds": round(elapsed, 3)
    }

    with open(meta_name, "w", encoding="utf-8") as jf:
        json.dump(metadata, jf, indent=2, ensure_ascii=False)

    print("Done.")
    print(f"Files added: {files_count}")
    print(f"Zip size: {metadata['zip_size_human']} ({metadata['zip_size_bytes']} bytes)")
    print(f"SHA-256: {sha}")
    print(f"Metadata written to: {meta_name}")

if __name__ == "__main__":
    main()

