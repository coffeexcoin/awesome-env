## Generate ABIs for all contracts automatically

Automatically extract and generate ABIs for all contracts in your Foundry project

Save this as `genabi.sh` and run it to automatically generate ABIs for all contracts and interfaces in your `src/` directory. The ABIs will be saved to the `abi/` directory as JSON files.

```bash
#!/bin/bash

if [ ! -d "src" ]; then
    echo "Error: src/ directory not found"
    exit 1
fi

# Create abi directory if it doesn't exist
mkdir -p abi

# Find all .sol files in src directory
sol_files=$(find src/ -name "*.sol" -type f)

if [ -z "$sol_files" ]; then
    echo "No .sol files found in src/ directory"
    exit 1
fi

# Array to store contract names
declare -a contracts

# Extract contract names from each .sol file
for file in $sol_files; do
    
    # Find lines with contract/interface/library declarations
    # Then extract ONLY the name using awk
    contract_names=$(grep -E '^\s*(abstract\s+)?(contract|interface)\s+[A-Za-z_][A-Za-z0-9_]*' "$file" | \
                     awk '{
                         for(i=1; i<=NF; i++) {
                             if($i == "contract" || $i == "interface" || $i == "library") {
                                 print $(i+1)
                                 break
                             }
                         }
                     }')
    
    if [ -n "$contract_names" ]; then
        while IFS= read -r contract; do
            if [ -n "$contract" ]; then
                # Remove any trailing characters like {, is, etc.
                # This removes everything after and including the first space, {, or comma
                clean_contract=$(echo "$contract" | sed 's/[[:space:]{,].*$//')
                if [ -n "$clean_contract" ]; then
                    contracts+=("$clean_contract")
                fi
            fi
        done <<< "$contract_names"
    fi
done

# Check if any contracts were found
if [ ${#contracts[@]} -eq 0 ]; then
    echo "No contracts found in any .sol files"
    exit 1
fi

for contract in "${contracts[@]}"; do    
    # Call forge inspect and save to file
    if forge inspect "$contract" abi --json > "abi/${contract}.json" 2>/dev/null; then
        # Check if the file has actual content (not empty)
        if [ -s "abi/${contract}.json" ]; then
            echo "✓ Successfully retrieved ABI for $contract"
        else
            echo "✗ Failed to retrieve ABI for $contract (empty output)"
            rm -f "abi/${contract}.json"  # Remove empty file
        fi
    else
        echo "✗ Failed to retrieve ABI for $contract"
    fi
done
```
