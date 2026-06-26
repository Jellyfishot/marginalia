<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title><%= mode === 'new' ? 'New entry' : 'Edit entry' %> · <%= siteTitle %></title>
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400..600&family=Source+Serif+4:ital,wght@0,400;0,600;1,400&family=Caveat:wght@500;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="/css/style.css">
</head>
<body>
  <div class="desk">
    <main class="page">
      <a class="back-link" href="/admin/dashboard">&larr; all entries</a>

      <h1 class="editor-title"><%= mode === 'new' ? 'A new entry' : 'Editing entry' %></h1>

      <% if (typeof error !== 'undefined' && error) { %>
        <p class="form-error"><%= error %></p>
      <% } %>
      <% if (typeof saved !== 'undefined' && saved) { %>
        <p class="form-success">Saved.</p>
      <% } %>

      <form method="POST" action="<%= mode === 'new' ? '/admin/new' : ('/admin/edit/' + post.id) %>" class="editor-form">
        <label for="title">Title</label>
        <input type="text" id="title" name="title" value="<%= post && post.title ? post.title : '' %>" placeholder="What's on your mind today?" required autofocus>

        <label for="body">Entry</label>
        <textarea id="body" name="body" class="lined-paper" rows="16" placeholder="Write freely. Markdown is supported — **bold**, *italic*, line breaks, lists, and so on."><%= post && post.body ? post.body : '' %></textarea>

        <label for="tags">Tags <span class="label-hint">(comma separated, optional)</span></label>
        <input type="text" id="tags" name="tags" value="<%= post && post.tags ? post.tags : '' %>" placeholder="gratitude, change, slow mornings">

        <label class="checkbox-row">
          <input type="checkbox" name="published" <%= post && post.published ? 'checked' : '' %>>
          Publish this entry so visitors can read it
        </label>

        <div class="editor-actions">
          <button type="submit" class="btn btn--primary">Save entry</button>
          <% if (mode === 'edit') { %>
            <a href="/post/<%= post.slug %>" target="_blank" rel="noopener" class="btn btn--ghost">Preview</a>
          <% } %>
        </div>
      </form>
    </main>
  </div>
</body>
</html>
