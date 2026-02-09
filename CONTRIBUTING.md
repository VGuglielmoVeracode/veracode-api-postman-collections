# Contributing

Thanks for helping improve these Veracode Postman collections! This guide covers how to add or update endpoints.

## How to Contribute

### Adding a New Endpoint

1. Identify which collection the endpoint belongs to (or create a new collection file if it's a new API family)
2. Open the relevant `.postman_collection.json` file
3. Add your endpoint to the appropriate `item` array following the existing format
4. Include:
   - A descriptive `name`
   - The correct HTTP `method`
   - A properly structured `url` with environment variables (`{{base_url}}`, `{{application_guid}}`, etc.)
   - Optional query parameters as `disabled: true` entries
   - Sample request `body` for POST/PUT requests
   - A brief `description`

### Updating an Existing Endpoint

1. Find the endpoint in the relevant collection file
2. Update the fields as needed
3. If adding new query parameters, add them as disabled entries so they don't break existing workflows

### Creating a New Collection

If Veracode adds an entirely new API family:

1. Copy an existing collection file as a template
2. Update the `info` block (name, description, Postman ID)
3. Keep the `event` block with the HMAC pre-request script unchanged
4. Add your endpoints to the `item` array
5. Update the `README.md` collections table

## Collection Format Standards

### Naming Conventions

- **Collection files:** `Veracode_{API_Name}_API.postman_collection.json`
- **Request names:** Use clear, action-oriented names (e.g., "List Applications", "Create Sandbox", "Get Findings")
- **Folder names:** Group related endpoints logically

### URL Structure

Always use environment variables for:
- Base URL: `{{base_url}}`
- Path parameters: `{{application_guid}}`, `{{sandbox_guid}}`, etc.
- Use Postman path variables (`:variable_name`) for less commonly used IDs

### Request Bodies

- Include realistic sample JSON payloads
- Use placeholder values that are clearly identifiable
- Reference environment variables where appropriate

### Query Parameters

- Include all documented query parameters
- Set optional/filter parameters as `"disabled": true`
- Add a `description` field explaining valid values

## Testing Your Changes

1. Import the modified collection into Postman
2. Set up the environment with valid credentials
3. Verify the pre-request HMAC script works (check the Authorization header in the console)
4. Test at least one request from the collection against the Veracode API

## Pull Request Guidelines

1. Keep changes focused -- one API family or feature per PR
2. Update the README.md if you add new collections or significant endpoints
3. Verify JSON is valid before committing (use `jq . < file.json` or Postman's import validation)
4. Include a brief description of what API endpoints were added/changed

## Questions?

If you're unsure which collection an endpoint belongs to or how to structure something, open an issue to discuss before submitting a PR.
