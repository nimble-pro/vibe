PDF Signature Tool

A simple, client-side web application that allows users to visually sign PDF documents directly in their browser. This tool provides an interactive way to upload a PDF, draw a signature, and place it precisely on any page before downloading the signed document.


Features

Upload PDF: Easily upload any PDF document from your local machine.

Draw Signature: A smooth, canvas-based signature pad to draw your signature using a mouse or touchscreen.

Interactive Placement: Preview the uploaded PDF in a modal window. Navigate through pages and click to select the exact location for the signature.

Client-Side Processing: All operations, including PDF rendering and modification, are done entirely in the browser. No files are uploaded to a server, ensuring user privacy.

Instant Download: Download the newly signed PDF document immediately after applying the signature.

Responsive Design: The interface is built with Tailwind CSS for a clean and responsive experience on both desktop and mobile devices.


How to Use

The process is straightforward and divided into three simple steps:

Upload PDF File: Click the file input button to select and upload the PDF document you wish to sign.

Create Your Signature: Use your mouse or finger to draw your signature in the designated signature box. You can use the "Clear Signature" button to start over if needed.


Place the Signature:

Click the "Select Location on Document" button. A preview of your PDF will appear in a pop-up window.

Navigate to the desired page using the "Next" and "Previous" buttons.

Click on the exact spot on the page where you want the signature to be placed. A red marker will indicate the selected position.

Click "Confirm Location" to close the preview. The page number and coordinates will be automatically filled in.

Apply and Download: Click the "Add Signature & Download File" button. The tool will process the file, embed your signature, and your browser will automatically download the signed PDF.


Technologies Used

HTML5: The core structure of the application.

Tailwind CSS: For styling and creating a responsive user interface.

JavaScript (ES6): For all the application logic.

pdf-lib.js: A powerful JavaScript library for creating and modifying PDF documents in the browser. Used here to embed the signature into the PDF.

PDF.js: A general-purpose, web standards-based platform for parsing and rendering PDFs. Used here to generate the interactive preview.


Running the Project

This is a static, client-side application. No build process or server is required. Simply open the signature_tool.html file in any modern web browser to run it.
