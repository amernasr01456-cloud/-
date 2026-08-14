function calculateShape(shape) {
    switch (shape.toLowerCase()) {
        case "circle":
            let radius = parseFloat(prompt("Enter radius (r):"));
            if (radius > 0) {
                let area = Math.PI * Math.pow(radius, 2);
                let perimeter = 2 * Math.PI * radius;
                console.log("--- Circle ---");
                console.log("Area: " + area.toFixed(2));
                console.log("Perimeter: " + perimeter.toFixed(2));
            } else {
                console.log("Please enter a valid number greater than zero.");
            }
            break;

        case "square":
            let side = parseFloat(prompt("Enter side length:"));
            if (side > 0) {
                let area = Math.pow(side, 2);
                let perimeter = 4 * side;
                console.log("--- Square ---");
                console.log("Area: " + area.toFixed(2));
                console.log("Perimeter: " + perimeter.toFixed(2));
            } else {
                console.log("Please enter a valid number greater than zero.");
            }
            break;

        case "rectangle":
            let length = parseFloat(prompt("Enter length:"));
            let width = parseFloat(prompt("Enter width:"));
            if (length > 0 && width > 0) {
                let area = length * width;
                let perimeter = 2 * (length + width);
                console.log("--- Rectangle ---");
                console.log("Area: " + area.toFixed(2));
                console.log("Perimeter: " + perimeter.toFixed(2));
            } else {
                console.log("Please enter valid numbers greater than zero.");
            }
            break;

        case "triangle":
            let base = parseFloat(prompt("Enter base length:"));
            let height = parseFloat(prompt("Enter height:"));
            let side1 = parseFloat(prompt("Enter side 1 length:"));
            let side2 = parseFloat(prompt("Enter side 2 length:"));
            let side3 = parseFloat(prompt("Enter side 3 length:"));
            
            if (base > 0 && height > 0 && side1 > 0 && side2 > 0 && side3 > 0) {
                let area = 0.5 * base * height;
                let perimeter = side1 + side2 + side3;
                console.log("--- Triangle ---");
                console.log("Area: " + area.toFixed(2));
                console.log("Perimeter: " + perimeter.toFixed(2));
            } else {
                console.log("Please enter valid numbers greater than zero.");
            }
            break;

        default:
            console.log("Unknown shape! Options: circle, square, rectangle, triangle.");
    }
}

let selectedShape = prompt("Enter shape name (circle / square / rectangle / triangle):");
calculateShape(selectedShape);


# -
تحسب المساحات
