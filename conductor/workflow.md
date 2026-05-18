# Project Workflow (Fast-Track)

## Guiding Principles

1. **The Plan is the Source of Truth:** All work must be tracked in `plan.md`.
2. **Speed & Simplicity:** Prioritize rapid prototyping and functional delivery.
3. **No Mandatory Automated Tests**: Focus on direct implementation and manual verification.
4. **Non-Interactive & CI-Aware:** Use non-interactive commands where possible.

## Task Workflow

1. **Select Task**: Choose the next task from `plan.md`.
2. **Mark In Progress**: Change status to `[~]`.
3. **Implement**: Write code to fulfill the task requirements.
4. **Manual Verification**: Test the changes in the browser/environment.
5. **Commit**: 
   - Stage changes.
   - Commit with a clear message (e.g., `feat: Add transition matrix UI`).
   - Append the first 7 chars of the commit hash to the task in `plan.md`.
6. **Mark Done**: Change status to `[x]`.

## Phase Completion Protocol

1. **Announce**: Inform the user the phase is done.
2. **Manual Verification Plan**: Provide a simple plan for the user to verify the entire phase.
3. **User Confirmation**: Await user approval.
4. **Checkpoint**: Create a commit `conductor(checkpoint): End of Phase X`.

## Quality Gates

- [ ] Functionality works as specified.
- [ ] UI is clean and responsive (Mobile-ready).
- [ ] No console errors.
- [ ] Code is readable and follows project style guides.

## Commit Guidelines
Use clear `type: description` format (e.g., `feat`, `fix`, `style`).
