Welcome to the OSNG wiki!
This guide is on how to use OSNGLib
# Encoding
```csharp
Encode.AnyToOSNG(file, Path.ChangeExtension(file, "osng"), (double pixels, double processed) =>
{
   if (processed == pixels)
   {
      progress.UpdateText("Compressing...");
      return;
   }
   prog = processed / pixels;
   progress.Report(prog);
});
```
3rd parameter is optional useful for progress bars
3rd parameter action parameters are:pixels, processed
pixels is the cuantity of pixels on a image
processed is the ammount of processed pixels
# Decoding
```csharp
Bitmap bmp = Decode.OSNGToPNG(file, (double pixels, double processed) =>
{
   prog = processed / pixels;
   progress.Report(prog);
   if (prog == 1)
   {
      progress.Dispose();
      progress.UpdateText("Exporting...");
   }
});
```
2rd parameter is the same as the Encode 3rd parameter