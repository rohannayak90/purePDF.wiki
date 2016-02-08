##Add a Rectangle
    __pdfContent = writer.getDirectContent();
    __pdfContent.saveState();
    __pdfContent.rectangle(
    	__columnTextCellBounds.lowerLeftX,
    	__columnTextCellBounds.lowerLeftY,
     	__columnTextCellBounds.upperRightX - __columnTextCellBounds.lowerLeftX,
    	__columnTextCellBounds.upperRightY - __columnTextCellBounds.lowerLeftY);
    __pdfContent.stroke();
    __pdfContent.restoreState();
