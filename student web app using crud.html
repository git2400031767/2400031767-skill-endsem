<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Student Notes App - CRUD</title>

  <!-- Simple styling -->
  <style>
    * {
      box-sizing: border-box;
      font-family: Arial, Helvetica, sans-serif;
    }

    body {
      margin: 0;
      padding: 0;
      background: #f4f6f9;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: flex-start;
    }

    .container {
      width: 95%;
      max-width: 900px;
      margin: 20px auto;
      background: #ffffff;
      border-radius: 8px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.08);
      padding: 20px;
    }

    h1 {
      text-align: center;
      margin-top: 0;
      color: #333;
    }

    .note-form {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 10px;
      margin-bottom: 15px;
      border: 1px solid #ddd;
      padding: 15px;
      border-radius: 6px;
      background: #fafafa;
    }

    .note-form label {
      font-size: 14px;
      color: #555;
      display: block;
      margin-bottom: 4px;
    }

    .note-form input,
    .note-form textarea {
      width: 100%;
      padding: 8px;
      border-radius: 4px;
      border: 1px solid #ccc;
      font-size: 14px;
    }

    .note-form textarea {
      resize: vertical;
      min-height: 80px;
    }

    .buttons-row {
      grid-column: 1 / -1;
      display: flex;
      gap: 10px;
      justify-content: flex-end;
      margin-top: 5px;
    }

    button {
      border: none;
      border-radius: 4px;
      padding: 8px 14px;
      cursor: pointer;
      font-size: 14px;
    }

    .btn-primary {
      background-color: #007bff;
      color: white;
    }

    .btn-secondary {
      background-color: #6c757d;
      color: white;
    }

    .btn-danger {
      background-color: #dc3545;
      color: white;
    }

    .btn-small {
      padding: 4px 8px;
      font-size: 12px;
    }

    .notes-list {
      margin-top: 10px;
    }

    .notes-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 8px;
    }

    .notes-header h2 {
      margin: 0;
      font-size: 18px;
      color: #333;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 5px;
    }

    th, td {
      border: 1px solid #ddd;
      padding: 8px;
      font-size: 14px;
      vertical-align: top;
    }

    th {
      background-color: #f1f1f1;
      text-align: left;
    }

    tr:nth-child(even) {
      background-color: #fafafa;
    }

    .empty-state {
      text-align: center;
      color: #777;
      margin-top: 10px;
      font-size: 14px;
    }

    @media (max-width: 600px) {
      th, td {
        font-size: 12px;
      }
      h1 {
        font-size: 22px;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Student Notes App (CRUD)</h1>

    <!-- FORM: Create / Update Note -->
    <form id="noteForm" class="note-form">
      <div>
        <label for="studentName">Student Name</label>
        <input type="text" id="studentName" placeholder="Enter student name" required />
      </div>

      <div>
        <label for="subject">Subject</label>
        <input type="text" id="subject" placeholder="Enter subject" required />
      </div>

      <div style="grid-column: 1 / -1;">
        <label for="noteText">Note</label>
        <textarea id="noteText" placeholder="Enter note details" required></textarea>
      </div>

      <!-- Hidden field to store id when editing -->
      <input type="hidden" id="noteId" />

      <div class="buttons-row">
        <button type="submit" class="btn-primary" id="saveBtn">Add Note</button>
        <button type="button" class="btn-secondary" id="clearBtn">Clear</button>
      </div>
    </form>

    <!-- NOTES LIST -->
    <div class="notes-list">
      <div class="notes-header">
        <h2>Saved Notes</h2>
        <button type="button" class="btn-danger btn-small" id="clearAllBtn">
          Delete All Notes
        </button>
      </div>

      <table id="notesTable">
        <thead>
          <tr>
            <th>#</th>
            <th>Student</th>
            <th>Subject</th>
            <th>Note</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody id="notesTbody">
          <!-- Notes will be inserted here dynamically -->
        </tbody>
      </table>

      <p id="emptyState" class="empty-state" style="display:none;">
        No notes yet. Add a new note using the form above.
      </p>
    </div>
  </div>

  <!-- JavaScript: CRUD Logic -->
  <script>
    // Key for localStorage
    const STORAGE_KEY = 'studentNotesList';

    // DOM references
    const noteForm = document.getElementById('noteForm');
    const studentNameInput = document.getElementById('studentName');
    const subjectInput = document.getElementById('subject');
    const noteTextInput = document.getElementById('noteText');
    const noteIdInput = document.getElementById('noteId');
    const saveBtn = document.getElementById('saveBtn');
    const clearBtn = document.getElementById('clearBtn');
    const clearAllBtn = document.getElementById('clearAllBtn');
    const notesTbody = document.getElementById('notesTbody');
    const emptyState = document.getElementById('emptyState');

    // Load notes from localStorage on page load
    document.addEventListener('DOMContentLoaded', () => {
      renderNotes();
    });

    // Helper: Get all notes from localStorage
    function getNotes() {
      const data = localStorage.getItem(STORAGE_KEY);
      return data ? JSON.parse(data) : [];
    }

    // Helper: Save notes array back to localStorage
    function saveNotes(notes) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(notes));
    }

    // Helper: Clear form
    function resetForm() {
      noteForm.reset();
      noteIdInput.value = '';
      saveBtn.textContent = 'Add Note';
    }

    // Render all notes to table
    function renderNotes() {
      const notes = getNotes();
      notesTbody.innerHTML = '';

      if (notes.length === 0) {
        emptyState.style.display = 'block';
        return;
      } else {
        emptyState.style.display = 'none';
      }

      notes.forEach((note, index) => {
        const tr = document.createElement('tr');

        tr.innerHTML = `
          <td>${index + 1}</td>
          <td>${note.studentName}</td>
          <td>${note.subject}</td>
          <td>${note.text}</td>
          <td>
            <button class="btn-secondary btn-small" onclick="editNote('${note.id}')">Edit</button>
            <button class="btn-danger btn-small" onclick="deleteNote('${note.id}')">Delete</button>
          </td>
        `;

        notesTbody.appendChild(tr);
      });
    }

    // CREATE or UPDATE on form submit
    noteForm.addEventListener('submit', function (e) {
      e.preventDefault();

      const studentName = studentNameInput.value.trim();
      const subject = subjectInput.value.trim();
      const text = noteTextInput.value.trim();
      const existingId = noteIdInput.value;

      if (!studentName || !subject || !text) {
        alert('Please fill all fields.');
        return;
      }

      let notes = getNotes();

      if (existingId) {
        // UPDATE
        notes = notes.map((note) =>
          note.id === existingId
            ? { ...note, studentName, subject, text }
            : note
        );
        saveBtn.textContent = 'Add Note';
      } else {
        // CREATE (new note)
        const newNote = {
          id: Date.now().toString(),
          studentName,
          subject,
          text,
        };
        notes.push(newNote);
      }

      saveNotes(notes);
      renderNotes();
      resetForm();
    });

    // EDIT: Fill form with existing note data
    window.editNote = function (id) {
      const notes = getNotes();
      const note = notes.find((n) => n.id === id);
      if (!note) return;

      studentNameInput.value = note.studentName;
      subjectInput.value = note.subject;
      noteTextInput.value = note.text;
      noteIdInput.value = note.id;
      saveBtn.textContent = 'Update Note';
      window.scrollTo({ top: 0, behavior: 'smooth' });
    };

    // DELETE: Remove a single note
    window.deleteNote = function (id) {
      if (!confirm('Delete this note?')) return;

      let notes = getNotes();
      notes = notes.filter((n) => n.id !== id);
      saveNotes(notes);
      renderNotes();
      resetForm();
    };

    // CLEAR FORM button
    clearBtn.addEventListener('click', function () {
      resetForm();
    });

    // DELETE ALL NOTES
    clearAllBtn.addEventListener('click', function () {
      if (!confirm('Delete ALL notes?')) return;

      localStorage.removeItem(STORAGE_KEY);
      renderNotes();
      resetForm();
    });
  </script>
</body>
</html>
