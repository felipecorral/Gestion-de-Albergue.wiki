#Contar camas de cada habitación:


      camas = fields.Integer('Camas', size=5)
      camas_id = fields.Many2many('product.template', string = 'Camas')

      def _compute_camas(self):
       self.camas=0
       for cam in self.camas_id:
        self.camas=self.camas + 1
