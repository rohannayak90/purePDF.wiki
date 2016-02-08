###Preparing for adding items to PDF
    var _buffer:ByteArray = new ByteArray();
    var _rect:RectangleElement = PageSize.A4
    var _writer:PdfWriter = PdfWriter.create(_buffer, _rect);
    var _document:PdfDocument = _writer.pdfDocument;

    __columnTextCellBounds = 
        M2NColumnCell.getCellBounds(
            new Point(_document.pageSize.width, _document.pageSize.height),
            new Rectangle(_pdfItem.x, _pdfItem.y, _pdfItem.width, _pdfItem.height)
        );

###Add a Text
    var __columnText:ColumnText = new ColumnText(__pdfContent);
    __columnText.alignment = _pdfItem.textAlign;
    __columnText.setSimpleColumn(__columnTextCellBounds.lowerLeftX, __columnTextCellBounds.lowerLeftY, __columnTextCellBounds.upperRightX, __columnTextCellBounds.upperRightY);
    __columnText.addText(new Phrase(_pdfItem.text, _font));
    __columnText.go();

###Add a Line
    __pdfContent = _writer.getDirectContent();
    __pdfContent.saveState();
    __pdfContent.setLineWidth(1/10);
    __pdfContent.moveTo(__columnTextCellBounds.lowerLeftX, __columnTextCellBounds.lowerLeftY);
    __pdfContent.lineTo(__columnTextCellBounds.lowerLeftX, __columnTextCellBounds.upperRightY);
    __pdfContent.stroke();
    __pdfContent.restoreState();

###Add a Rectangle
    __pdfContent = _writer.getDirectContent();
    __pdfContent.saveState();
    __pdfContent.rectangle(
    	__columnTextCellBounds.lowerLeftX,
    	__columnTextCellBounds.lowerLeftY,
     	__columnTextCellBounds.upperRightX - __columnTextCellBounds.lowerLeftX,
    	__columnTextCellBounds.upperRightY - __columnTextCellBounds.lowerLeftY);
    __pdfContent.stroke();
    __pdfContent.restoreState();


