#!/usr/bin/env bash
set -euo pipefail

read -r -s -p "Enter Client ID: " CLIENT_ID
echo  # newline
read -r -s -p "Enter Client Secret: " CLIENT_SECRET
echo  # newline
read -r -s -p "Enter Tenant ID: " TENANT_ID
echo  # newline

TOKEN_URL="https://login.microsoftonline.com/${TENANT_ID}/oauth2/v2.0/token"

TOKEN=$(curl -s --fail \
    -d "grant_type=client_credentials" \
    -d "client_id=${CLIENT_ID}" \
    -d "client_secret=${CLIENT_SECRET}" \
    -d "scope=https://graph.microsoft.com/.default" \
    -d "resource=https://graph.microsoft.com" \
    "${TOKEN_URL}" \
    | sed -n 's/.*"access_token":"\([^"]*\)".*/\1/p')

if [[ -z "${TOKEN:-}" ]]; then
    echo "Error: Failed to extract access token." >&2
    exit 1
fi

OUTPUT_FILE="graph_api_response_$(date +%s).txt"

curl -s --fail \
    -H "Authorization: Bearer ${TOKEN}" \
    -H "Accept: application/json" \
    "https://graph.microsoft.com/v1.0/g/security/secureScores" > "${OUTPUT_FILE}"

curl -s --fail \
    -H "Authorization: Bearer ${TOKEN}" \
    -H "Accept: application/json" \
    "https://graph.microsoft.com/v1.0/g/security/secureScores?top=1" > "${OUTPUT_FILE}_top1"
